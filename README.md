# Awesome Generative Visual Reasoning

*A curated list of works on **generative visual reasoning**: using image and video generation to solve visual problems, rather than to depict them.*

![overview](./figures/survey_photo2.png)


[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/ziqihuangg/Awesome-Generative-Visual-Reasoning)
![visitors](https://visitor-badge.laobi.icu/badge?page_id=ziqihuangg.Awesome-Generative-Visual-Reasoning)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](https://github.com/ziqihuangg/Awesome-Generative-Visual-Reasoning/pulls)

This repository is the paper list for the survey **A Survey of Generative Visual Reasoning**.

## Overview

Generative models are increasingly asked to **solve** visual problems rather than merely depict them. A system that generates a video of a ball rolling off a table may follow a trajectory computed by an external simulator, or it may predict the ball's motion itself. Both can produce a correct video, yet **where the task-relevant inference takes place** is entirely different.

This survey organizes the field around that distinction:

- **Task side — what must be inferred.** Tasks are classified by the type of task-relevant state (discrete/relational, structured, dense) and the temporal scope of correctness (terminal-supported vs. trajectory-supported), giving **six task categories**.
- **System side — how the capability reaches the generator.** Every method is described by three dimensions: the **capability source** (where the information comes from), the **capability carrier** (the representation that holds it), and the **capability bridge** (the mechanism by which it influences generation). We identify **five capability bridges**: Internalisation, Plan-then-Render, Latent Transfer, Interleaving, and Verification.

The five bridges are not mutually exclusive — a system may plan explicitly and then verify — but each describes a structurally different way of supplying reasoning capability to visual generation.

### Table of Contents

- [1. Task Taxonomy](#1-task-taxonomy)
  - [1.1. Six Task Categories](#11-six-task-categories)
  - [1.2. What Falls Outside](#12-what-falls-outside)
- [2. Capability Sources and Carriers](#2-capability-sources-and-carriers)
- [3. Capability Bridges and Methods](#3-capability-bridges-and-methods)
  - [3.1. Internalisation](#31-internalisation)
  - [3.2. Plan-then-Render](#32-plan-then-render)
  - [3.3. Latent Transfer](#33-latent-transfer)
  - [3.4. Interleaving](#34-interleaving)
  - [3.5. Verification](#35-verification)
- [4. Evaluation](#4-evaluation)
  - [4.1. Benchmarks](#41-benchmarks)
  - [4.2. Reasoning Attribution](#42-reasoning-attribution)
- [5. Related Surveys](#5-related-surveys)
- [6. Other Useful Resources](#6-other-useful-resources)
- [7. Acknowledgements](#7-acknowledgements)

## 1. Task Taxonomy

Correctness of a generated image or video is not a matter of visual realism alone. A model may correctly predict where a ball lands while generating an invalid trajectory, or produce a plausible video with incorrect event ordering. The taxonomy describes **what must be correct**, independent of architecture or task difficulty, and independent of whether the task admits a single solution or many.

### 1.1. Six Task Categories

Two cuts, in this order. The **state type** is what kind of task-relevant information must be inferred and preserved. The **temporal scope** is whether a correct final state suffices, or the intermediate states and transitions must also be valid.

| | Discrete / Relational state | Structured state | Dense state |
|---|---|---|---|
| **Terminal-supported** (final state decides) | Sudoku; relation-graph completion | Block rearrangement; 3D object placement | Folding; deformation |
| **Trajectory-supported** (path must be valid too) | Sokoban; Tower of Hanoi | Maze navigation; projectile motion | Pouring dynamics; knot tying |

- **Terminal-supported tasks** are scored by whether the final configuration satisfies the task constraints; a single image is often a sufficient output.
- **Trajectory-supported tasks** additionally require valid intermediate states and transitions — the path is part of the answer. A sequence of states or full video is needed, and a visually plausible final frame cannot compensate for an invalid trajectory.
- **Full video is useful when correctness depends on continuous motion, contact, or physical changes** that cannot be represented by sparse states. More complex outputs are not automatically better: the output format should contain what the evaluation needs and no more.

### 1.2. What Falls Outside

- **Depiction without inference.** If the input already entails the answer — restoration, inpainting where the missing content is specified, layout-conditioned generation once the arrangement is fixed — nothing task-relevant must be inferred.
- **Open-ended generation with no correctness criterion.** Make it look good; make a clip broadly plausible. No task-grounded property has to take one value rather than another.
- **Output-side quality constraints.** No flicker, smooth motion, stable appearance, a requested style: conditions on the artefact rather than on the depicted situation.
- **Reasoning need not happen in pixels.** A language model deriving a causal chain that a generator renders is in scope — the definition is task-centered, not architecture-centered. Conversely, generating intermediate images does not by itself establish that the generator performed the reasoning.

## 2. Capability Sources and Carriers

A **capability source** identifies where the ability to infer task-relevant information comes from. Sources are defined by capability provenance, not by architectural boundaries: a jointly trained encoder is part of the generative system, whereas an independently pretrained model is a separate source.

| Source | Where the competence comes from |
|---|---|
| **Data** | Regularities absorbed during pretraining — dynamics, spatial structure, physical priors |
| **Language models** | Semantic reasoning, decomposition, planning |
| **Multimodal models** | Inferring or evaluating information from visual and language inputs |
| **Simulators & formal systems** | Computing states or judgments from explicit models and rules |
| **Pretrained teachers** | Representations or supervision through alignment, guidance, or scoring |

A **capability carrier** is the representation that holds the task-relevant information. The carrier should preserve the task-relevant state without adding unnecessary complexity:

| Carrier | What it holds | Typical failure |
|---|---|---|
| **Natural language** | Relations and procedures | Cannot say *where*, *how much*, or exactly *when* |
| **Structured states** | Layouts, poses, trajectories, programs | Cannot leave a fixed vocabulary |
| **Continuous latents** | Information in learned features | Cannot be read, edited, or checked |
| **Visual states** | Keyframes, sketches, storyboards | Cannot express uncertainty |
| **Evaluation signals** | Scores, validity, errors | No more than the verifier can detect |

The same source may produce different carriers, and the same carrier may reach the generator through different bridges.

## 3. Capability Bridges and Methods

The spine of the survey. A **capability bridge** specifies how task-relevant information affects visual generation. Five bridges, each described by its mechanism, what it contributes, and what it structurally cannot supply. The groups follow the method tree of the survey (Fig. "Method tree of generative visual reasoning"): **methods are filed by their primary bridge** — hybrid methods may use secondary bridges, and each method is cited once.

| Bridge | Mechanism | Contributes | Cannot supply |
|---|---|---|---|
| **Internalisation** | Capability learned into the generator through training | Works when task dynamics are hard to state explicitly | Hard to tell whether the model learned the reasoning or only visual patterns |
| **Plan-then-Render** | An explicit plan is produced before generation | Interpretable intermediate results | Depends on the quality of the plan |
| **Latent Transfer** | Features passed from an external model into the generator | Transfers complex knowledge without text | Less direct control over what information is used |
| **Interleaving** | Generated visual states reused in subsequent steps | Later decisions can depend on generated states | Intermediate states must affect subsequent generation, not just serve as outputs |
| **Verification** | Candidates evaluated and feedback returned | Improves reliability | Does not show that the generator performs the reasoning |

### 3.1. Internalisation

Capabilities learned by the generator `G_θ` from training data or external supervision, optionally elicited through contextual demonstrations. At inference there is no external reasoning module: prompt (or image, or action) in, generation out.

**Foundation World Models**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Genie 3` | Genie 3: A New Frontier for World Models | 2025 | - | [Blog](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) |
| `Genie 2` | Genie 2: A Large-Scale Foundation World Model | 2024 | - | [Blog](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/) |
| `Cosmos` | Cosmos World Foundation Model Platform for Physical AI | 2025 | [2501.03575](https://arxiv.org/abs/2501.03575) | - |
| `Sora` | Video Generation Models as World Simulators | 2024 | - | [Report](https://openai.com/index/video-generation-models-as-world-simulators/) |
| `GameNGen` | Diffusion Models Are Real-Time Game Engines | 2024 | [2408.14837](https://arxiv.org/abs/2408.14837) | [Project](https://gamengen.github.io) |
| `UniSim` | Learning Interactive Real-World Simulators | ICLR 2024 | [2310.06114](https://arxiv.org/abs/2310.06114) | [Project](https://universal-simulator.github.io) |
| `Genie` | Genie: Generative Interactive Environments | 2024 | [2402.15391](https://arxiv.org/abs/2402.15391) | - |
| `DIAMOND` | Diffusion for World Modeling: Visual Details Matter in Atari | 2024 | [2405.12399](https://arxiv.org/abs/2405.12399) | - |
| `GAIA-1` | GAIA-1: A Generative World Model for Autonomous Driving | 2023 | [2309.17080](https://arxiv.org/abs/2309.17080) | - |

**Task-Supervised Learning**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Vision Banana` | Image Generators are Generalist Vision Learners | 2026 | [2604.20329](https://arxiv.org/abs/2604.20329) | - |
| `GenCeption` | Video Generation Models are General-Purpose Vision Learners | ECCV 2026 | - | - |
| `Goal Force` | Goal Force: Teaching Video Models To Accomplish Physics-Conditioned Goals | CVPR 2026 | - | - |
| `UniVerse` | UniVerse: Empower Unified Generation with Reasoning and Knowledge | CVPR 2026 | - | - |

**Representation Alignment**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `MMPhysVideo` | MMPhysVideo: Physically Plausible Video Generation Through Joint RGB-Perception Modeling | 2026 | [2604.02817](https://arxiv.org/abs/2604.02817) | - |
| `PHANTOM` | PHANTOM: Physics-Infused Video Generation via Joint Modeling of Visual and Latent Physical Dynamics | CVPR 2026 | - | - |
| `Geometry Forcing` | Geometry Forcing: Marrying Video Diffusion and 3D Representation for Consistent World Modeling | ICLR 2026 | - | - |
| `MoAlign` | MoAlign: Motion-Centric Representation Alignment for Video Diffusion Models | ICLR 2026 | - | - |
| `PhysAlign` | PhysAlign: Physics-Coherent Image-to-Video Generation through Feature and 3D Representation Alignment | 2026 | [2603.13770](https://arxiv.org/abs/2603.13770) | - |
| `VideoREPA` | VideoREPA: Learning Physics for Video Generation through Relational Alignment with Foundation Models | NeurIPS 2025 | [2505.23656](https://arxiv.org/abs/2505.23656) | - |

**In-Context Conditioning**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Video4Spatial` | Video4Spatial: Towards Visuospatial Intelligence with Context-Guided Video Generation | 2025 | [2512.03040](https://arxiv.org/abs/2512.03040) | - |
| `MiniMax-H3` | Can MiniMax-H3 Reason About the Physical World? An Evaluation of Omni-Modal Generative Model | 2026 | [2609.18323](https://arxiv.org/abs/2609.18323) | - |
| `Video ICL` | Video In-Context Learning: Autoregressive Transformers are Zero-Shot Video Imitators | ICLR 2025 | - | - |
| `Video DiT` | Video Diffusion Transformers are In-Context Learners | 2024 | [2412.10783](https://arxiv.org/abs/2412.10783) | - |

### 3.2. Plan-then-Render

An LLM, multimodal model, or simulator first produces a plan — textual instructions, structured layouts, temporal trajectories, or visual states — and the generator then renders it: `p = S(x)`, `Y = G(x, p)`.

**Language Plans**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `ViMax` | ViMax: Agentic Video Generation | 2026 | [2606.07649](https://arxiv.org/abs/2606.07649) | - |
| `UniReasoner` | Large Language Models are Universal Reasoners for Visual Generation | 2026 | [2605.04040](https://arxiv.org/abs/2605.04040) | - |
| `Vid-PRE` | From Evaluation to Enhancement: Benchmarking and Improving Think-with-Video Reasoning for Video Generative Models | ECCV 2026 | [2609.11242](https://arxiv.org/abs/2609.11242) | - |
| `ThinkGen` | ThinkGen: Generalized Thinking for Visual Generation | CVPR 2026 | - | - |
| `DramaDirector` | DramaDirector: Geometry-Guided Short Drama Generation | 2026 | [2606.24107](https://arxiv.org/abs/2606.24107) | - |
| `CoAgent` | CoAgent: Collaborative Planning and Consistency Agent for Coherent Video Generation | 2025 | [2512.22536](https://arxiv.org/abs/2512.22536) | - |
| `Camera Artist` | Camera Artist: A Multi-Agent Framework for Cinematic Language Storytelling Video Generation | 2026 | [2604.09195](https://arxiv.org/abs/2604.09195) | - |
| `MAViS` | MAViS: A Multi-Agent Framework for Long-Sequence Video Storytelling | EACL 2026 | - | - |
| `Mora` | Mora: Enabling Generalist Video Generation via A Multi-Agent Framework | 2024 | [2403.13248](https://arxiv.org/abs/2403.13248) | - |
| `StoryAgent` | StoryAgent: Customized Storytelling Video Generation via Multi-Agent Collaboration | 2024 | [2411.04925](https://arxiv.org/abs/2411.04925) | - |
| `Automated Movie Generation` | Automated Movie Generation via Multi-Agent CoT Planning | 2025 | [2503.07314](https://arxiv.org/abs/2503.07314) | - |

**Structured Layouts / Code**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Claude Opus 5.5` | Introducing Claude Opus 5.5 | 2026 | - | [Post](https://www.anthropic.com/claude-opus-5-5) |
| `GPT-6 Astra` | GPT-6 Astra: A New Generation of Intelligence | 2026 | - | [Post](https://openai.com/index/gpt-6-astra/) |
| `3D Scratchpad` | 3D Space as a Scratchpad for Editable Text-to-Image Generation | CVPR 2026 | - | - |
| `VideoDirectorGPT` | VideoDirectorGPT: Consistent Multi-scene Video Generation via LLM-Guided Planning | COLM 2024 | [2309.15091](https://arxiv.org/abs/2309.15091) | [Project](https://videodirectorgpt.github.io) |
| `LLM-grounded Video Diffusion` | LLM-grounded Video Diffusion Models | ICLR 2024 | [2309.17444](https://arxiv.org/abs/2309.17444) | [Project](https://llm-grounded-video-diffusion.github.io) |
| `GLIGEN` | GLIGEN: Open-Set Grounded Text-to-Image Generation | CVPR 2023 | [2301.18436](https://arxiv.org/abs/2301.18436) | [Code](https://github.com/gligen/GLIGEN) |

**Motion / Physical Trajectories**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Robot-Factored World Models` | Robot-Factored World Models via Robot Rendering | 2026 | [2607.22535](https://arxiv.org/abs/2607.22535) | [Project](https://bjkim95.github.io/rofacto) |
| `Simulator In-the-Loop` | Physical Simulator In-the-Loop Video Generation | CVPR 2026 | - | - |
| `MoReGen` | MoReGen: Multi-Agent Motion-Reasoning Engine for Code-based Text-to-Video Synthesis | CVPR 2026 | - | - |
| `NEWTON` | NEWTON: Agentic Planning for Physically Grounded Video Generation | 2026 | [2605.18396](https://arxiv.org/abs/2605.18396) | [Project](https://Newton026.github.io/newton) |
| `PhiZero` | PhiZero: A World Model Built Around Physical Language | 2026 | [2607.28624](https://arxiv.org/abs/2607.28624) | [Project](https://phi-zero.github.io) |
| `PhysGM` | PhysGM: Large Physical Gaussian Model for Feed-Forward 4D Synthesis | CVPR 2026 | [2508.13911](https://arxiv.org/abs/2508.13911) | [Project](https://hihixiaolv.github.io/PhysGM.github.io) |
| `PhysCtrl` | PhysCtrl: Generative Physics for Controllable and Physics-Grounded Video Generation | NeurIPS 2025 | [2509.20358](https://arxiv.org/abs/2509.20358) | [Project](https://cwchenwang.github.io/physctrl) |
| `PhysChoreo` | PhysChoreo: Physics-Controllable Video Generation with Part-Aware Semantic Grounding | 2025 | [2511.20562](https://arxiv.org/abs/2511.20562) | - |
| `NewtonGen` | NewtonGen: Physics-Consistent and Controllable Text-to-Video Generation via Neural Newtonian Dynamics | 2025 | [2509.21309](https://arxiv.org/abs/2509.21309) | - |
| `PhysGen` | PhysGen: Rigid-Body Physics-Grounded Image-to-Video Generation | ECCV 2024 | [2409.18964](https://arxiv.org/abs/2409.18964) | [Project](https://stevenlsw.github.io/physgen) |
| `CinemaTraj` | CinemaTraj: Composing Atomic Camera Trajectories for 3D Scenes with LLM Agents | 2026 | [2607.26910](https://arxiv.org/abs/2607.26910) | [Project](https://cinematraj.github.io) |
| `VLIPP` | VLIPP: Towards Physically Plausible Video Generation with Vision and Language Informed Physical Prior | ICCV 2025 | [2503.23368](https://arxiv.org/abs/2503.23368) | [Project](https://madaoer.github.io/projects/physically_plausible_video_generation) |
| `DirectorLLM` | Llama Learns to Direct: DirectorLLM for Human-Centric Video Generation | BMVC 2025 | [2412.14484](https://arxiv.org/abs/2412.14484) | - |
| `Equation Discovery` | Physics-Grounded Motion Forecasting via Equation Discovery for Trajectory-Guided Image-to-Video Generation | 2025 | [2507.06830](https://arxiv.org/abs/2507.06830) | - |

**Visual / Storyboard Plans**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Sketch-Guided Verification` | Planning with Sketch-Guided Verification for Physics-Aware Video Generation | 2025 | [2511.17450](https://arxiv.org/abs/2511.17450) | [Project](https://sketchverify.github.io) |
| `CANVAS` | CANVAS: Continuity-Aware Narratives via Visual Agentic Storyboarding | 2026 | [2604.13452](https://arxiv.org/abs/2604.13452) | - |
| `CineVerse` | CineVerse: Consistent Keyframe Synthesis for Cinematic Scene Composition | WACV 2026 | [2504.19894](https://arxiv.org/abs/2504.19894) | [Project](https://cinevers.github.io) |
| `PhyRPR` | PhyRPR: Training-Free Physics-Constrained Video Generation | 2026 | [2601.09255](https://arxiv.org/abs/2601.09255) | - |
| `OrthoPhys` | OrthoPhys: Physically Plausible Video Generation with Orthogonal-View Geometry Guidance | 2026 | [2603.18639](https://arxiv.org/abs/2603.18639) | - |
| `CausalMotion` | CausalMotion: Structured Physical Reasoning as Keyframe and Trajectory Guidance for Training-Free Video Generation | 2026 | [2606.14317](https://arxiv.org/abs/2606.14317) | [Project](https://zhuangsh0713.github.io/CausalMotion) |
| `Event-Centric Causal Thought` | Chain of Event-Centric Causal Thought for Physically Plausible Video Generation | CVPR 2026 | [2603.09094](https://arxiv.org/abs/2603.09094) | [Code](https://github.com/ZixuanWang0525/CoECT) |
| `VChain` | VChain: Chain-of-Visual-Thought for Reasoning in Video Generation | ACL 2026 Findings | - | - |

### 3.3. Latent Transfer

A source model (typically a frozen MLLM or LLM) infers task-relevant information from the input, a transfer function turns it into a latent representation `z`, and `z` is injected into the generator: `z = T(S(x))`, `Y = G(x, z)`. Common interfaces include learned queries, Q-Former queries, hidden-state projection, feature fusion, and cross/shared/joint attention.

**Knowledge Features**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Mural` | Mural: Transferring LLM Knowledge to Image Generation via Mixture-of-Transformers | 2026 | [2606.29013](https://arxiv.org/abs/2606.29013) | - |
| `UniLiP` | UniLiP: Adapting CLIP for Unified Multimodal Understanding, Generation and Editing | ICLR 2026 | - | - |
| `OpenUni` | OpenUni: A Simple Baseline for Unified Multimodal Understanding and Generation | 2025 | [2505.23661](https://arxiv.org/abs/2505.23661) | - |
| `MetaQueries` | Transfer between Modalities with MetaQueries | 2025 | [2504.06256](https://arxiv.org/abs/2504.06256) | - |

**Projection / Fusion**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `ParaUni` | ParaUni: Enhance Generation in Unified Multimodal Model with Reinforcement-driven Hierarchical Parallel Information Interaction | 2026 | [2512.05422](https://arxiv.org/abs/2512.05422) | - |
| `Bifrost-1` | Bifrost-1: Bridging Multimodal LLMs and Diffusion Models with Patch-level CLIP Latents | NeurIPS 2025 | - | - |

**Spatial / Dynamic Features**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Qwen-RobotWorld` | Qwen-RobotWorld Technical Report: Unifying Embodied World Modeling through Language-Conditioned Video Generation | 2026 | [2606.17030](https://arxiv.org/abs/2606.17030) | - |
| `ReasonBrain` | Reasoning to Edit: Hypothetical Instruction-Based Image Editing with Visual Reasoning | ICML 2026 | - | - |
| `SmartEdit` | SmartEdit: Exploring Complex Instruction-based Image Editing with Multimodal Large Language Models | CVPR 2024 | - | - |
| `MetaCanvas` | Exploring MLLM-Diffusion Information Transfer with MetaCanvas | 2025 | [2512.11464](https://arxiv.org/abs/2512.11464) | - |

### 3.4. Interleaving

Textual reasoning and generated visual states alternate: `s_t = G(r_t)`, `r_{t+1} = F(r_t, s_t)`. Each image can condition the next reasoning step, so a text step can leave a variable unbound until a later image binds it.

**Unified Multimodal Sequences**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Ψ-0.6` | Ψ-0.6: Adaptive Streams of Thought in a Unified Vision-Language World Model | 2026 | [2610.32177](https://arxiv.org/abs/2610.32177) | [Project](https://github.com/neuroailab/psi-0.6) |
| `DuoGen` | DuoGen: Towards Autonomous Interleaved Multimodal Generation | CVPR 2026 | - | - |
| `BAGEL` | Emerging Properties in Unified Multimodal Pretraining | 2025 | [2505.14683](https://arxiv.org/abs/2505.14683) | [Code](https://github.com/ByteDance-Seed/BAGEL) |
| `Emu3` | Emu3: Next-Token Prediction is All You Need | 2024 | [2409.18869](https://arxiv.org/abs/2409.18869) | - |
| `Janus-Pro` | Janus-Pro: Unified Multimodal Understanding and Generation with Data and Model Scaling | 2025 | [2501.17811](https://arxiv.org/abs/2501.17811) | [Code](https://github.com/deepseek-ai/Janus) |
| `Janus` | Janus: Decoupling Visual Encoding for Unified Multimodal Understanding and Generation | CVPR 2025 | - | [Code](https://github.com/deepseek-ai/Janus) |
| `Transfusion` | Transfusion: Predict the Next Token and Diffuse Images with One Multi-Modal Model | ICLR 2025 | - | - |
| `Show-o` | Show-o: One Single Transformer to Unify Multimodal Understanding and Generation | ICLR 2025 | - | [Code](https://github.com/showlab/Show-o) |
| `Chameleon` | Chameleon: Mixed-Modal Early-Fusion Foundation Models | 2024 | [2405.09818](https://arxiv.org/abs/2405.09818) | - |

**Visual Reasoning States**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Gen-VCoT` | Gen-VCoT: Generative Visual Chain-of-Thought Reasoning via Diffusion-Based RGB Intermediate Representations | 2026 | [2606.16783](https://arxiv.org/abs/2606.16783) | - |
| `OpenCoF` | OpenCoF: Learning to Reason Through Video Generation | 2026 | [2607.08763](https://arxiv.org/abs/2607.08763) | - |
| `How and What to Imagine?` | How and What to Imagine? Visual Thinking in Unified Multimodal Models for Cross-View Spatial Reasoning | 2026 | [2605.27310](https://arxiv.org/abs/2605.27310) | - |
| `WM-VLM` | WM-VLM: Probing Internal World Models for Interleaved Visual-Textual Reasoning | 2026 | [2609.34826](https://arxiv.org/abs/2609.34826) | - |
| `SpatialImaginer` | SpatialImaginer: Towards Adaptive Visual Imagination for Spatial Reasoning | 2026 | [2604.17385](https://arxiv.org/abs/2604.17385) | - |
| `ThinkMorph` | ThinkMorph: Emergent Properties in Multimodal Interleaved Chain-of-Thought Reasoning | 2025 | [2510.27492](https://arxiv.org/abs/2510.27492) | - |
| `MVoT` | Imagine While Reasoning in Space: Multimodal Visualization-of-Thought | ICML 2025 | - | - |
| `Chain of Images` | Chain of Images for Intuitively Reasoning | 2023 | [2311.09241](https://arxiv.org/abs/2311.09241) | - |

**Progressive Generation / Editing**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `DeltaV` | DeltaV: Thinking with Visual State Updates in Unified Large Multimodal Models | 2026 | [2607.08434](https://arxiv.org/abs/2607.08434) | - |
| `MIRA` | MIRA: Multimodal Iterative Reasoning Agent for Image Editing | CVPR 2026 Findings | - | - |
| `Thinking-while-Generating` | Thinking-while-Generating: Interleaving Textual Reasoning throughout Visual Generation | CVPR 2026 | - | - |
| `Think in Strokes` | Think in Strokes, Not Pixels: Process-Driven Image Generation via Interleaved Reasoning | 2026 | [2604.04746](https://arxiv.org/abs/2604.04746) | - |
| `Shape of Thought` | Shape of Thought: Progressive Object Assembly via Visual Chain-of-Thought | 2026 | [2601.21081](https://arxiv.org/abs/2601.21081) | - |
| `Uni-CoT` | Uni-cot: Towards Unified Chain-of-Thought Reasoning Across Text and Vision | 2026 | [2508.05606](https://arxiv.org/abs/2508.05606) | - |
| `Thinking with Generated Images` | Thinking with Generated Images | 2025 | [2505.22525](https://arxiv.org/abs/2505.22525) | - |

### 3.5. Verification

Generated images, videos, denoising states, or trajectories are evaluated by a verifier — a VLM, learned scorer, rule checker, or physics simulator — and the resulting signal drives training, search, or revision: `a_t = V(y_t) → {train, search, revise}`.

**Reward / Verifier Training**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `VJEPA-2 Reward` | Improving the Physics of Video Generation with VJEPA-2 Reward Signal | 2025 | [2510.21840](https://arxiv.org/abs/2510.21840) | - |
| `VIGOR` | VIGOR: VIdeo Geometry-Oriented Reward for Temporal Generative Alignment | ECCV 2026 | - | - |
| `Re-Align` | Re-Align: Structured Reasoning-guided Alignment for In-Context Image Generation and Editing | CVPR 2026 | - | - |
| `PhyCo` | PhyCo: Learning Controllable Physical Priors for Generative Motion | CVPR 2026 | - | - |
| `SRUM` | SRUM: Fine-Grained Self-Rewarding for Unified Multimodal Models | 2025 | [2510.12784](https://arxiv.org/abs/2510.12784) | - |
| `World Model Self-Distillation` | World Model Self-Distillation: Training World Models to Solve General Tasks | 2026 | [2606.12072](https://arxiv.org/abs/2606.12072) | - |
| `Self-Reflective RL` | Self-Reflective Reinforcement Learning for Diffusion-based Image Reasoning Generation | 2025 | [2505.22407](https://arxiv.org/abs/2505.22407) | - |
| `AlphaGRPO` | AlphaGRPO: Unlocking Self-Reflective Multimodal Generation in Unified Multimodal Models via Decompositional Verifiable Reward | ICML 2026 | - | - |
| `VBVR-Pro` | VBVR-Pro: A Scalable and Verifiable Suite for Native Visual Reasoning | 2026 | [2608.26105](https://arxiv.org/abs/2608.26105) | - |
| `Wan-R1` | Wan-R1: Verifiable-Reinforcement Learning for Video Reasoning | 2026 | [2603.27866](https://arxiv.org/abs/2603.27866) | - |
| `VideoRLVR` | Video Models Can Reason with Verifiable Rewards | 2026 | [2605.15458](https://arxiv.org/abs/2605.15458) | [Project](https://darthzhu.github.io/VideoRLVR-page) |
| `Science-T2I` | Science-T2I: Addressing Scientific Illusions in Image Synthesis | CVPR 2025 | - | - |

**Inference-Time Search**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `Video-T1` | Video-T1: Test-Time Scaling for Video Generation | ICCV 2025 | [2503.18942](https://arxiv.org/abs/2503.18942) | [Project](https://liuff19.github.io/Video-T1) |
| `WMReward` | Inference-time Physics Alignment of Video Generative Models with Latent World Models | CVPR 2026 | - | - |
| `Generation Navigator` | Generation Navigator: A State-Aware Agentic Framework for Image Generation | 2026 | [2605.17969](https://arxiv.org/abs/2605.17969) | - |
| `Temporal Backtracking Search` | Temporal Backtracking Search for Test-time Generative Video Reasoning | 2026 | [2606.13861](https://arxiv.org/abs/2606.13861) | - |
| `MILR` | MILR: Improving Multimodal Image Generation via Test-Time Latent Reasoning | ICLR 2026 | - | - |
| `Video Models Reason Early` | Video Models Reason Early: Exploiting Plan Commitment for Maze Solving | 2026 | [2603.30043](https://arxiv.org/abs/2603.30043) | - |
| `VFScale` | VFScale: Intrinsic Reasoning through Verifier-Free Test-time Scalable Diffusion Model | ICLR 2026 | - | - |

**Verify / Repair Loops**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `VLM Self-Refinement` | Bootstrapping Physics-Grounded Video Generation through VLM-Guided Iterative Self-Refinement | 2025 | [2511.20280](https://arxiv.org/abs/2511.20280) | - |
| `MIRA-Visual-CoT` | When Visualizing is the First Step to Reasoning: MIRA, a Benchmark for Visual Chain-of-Thought | CVPR 2026 | - | - |
| `PhyT2V` | PhyT2V: LLM-Guided Iterative Self-Refinement for Physics-Grounded Text-to-Video Generation | CVPR 2025 | - | [Code](https://github.com/pittisl/PhyT2V) |
| `VideoGen-Agent` | VideoGen-Agent: Reinforcing Video Generation Agents | 2026 | [2609.24997](https://arxiv.org/abs/2609.24997) | - |
| `CollabVR` | CollabVR: Collaborative Video Reasoning with Vision-Language and Video Generation Models | 2026 | [2605.08735](https://arxiv.org/abs/2605.08735) | [Project](https://joow0n-kim.github.io/collabvr-project-page) |
| `SCOPE` | SCOPE: Structured Decomposition and Conditional Skill Orchestration for Complex Image Generation | 2026 | [2605.08043](https://arxiv.org/abs/2605.08043) | - |
| `SciGen-Verifier` | SciGen-Verifier: A Multimodal Reasoner for Explainable Verification in Scientific Image Generation | 2026 | [2609.33399](https://arxiv.org/abs/2609.33399) | - |
| `OmniVerifier-M1` | OmniVerifier-M1: Multimodal Meta-Verifier with Explicit Structured Recalibration | 2026 | [2605.28805](https://arxiv.org/abs/2605.28805) | - |
| `OmniVerifier` | Generative Universal Verifier as Multimodal Meta-Reasoner | ICLR 2026 | - | - |

**Editing / Interleaved Feedback**

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `InterleaveThinker` | InterleaveThinker: Reinforcing Agentic Interleaved Generation | 2026 | [2606.13679](https://arxiv.org/abs/2606.13679) | - |
| `IntentEdit` | IntentEdit: Multi-Agent Reasoning for Intent-Driven Complex Image Editing | CVPR 2026 Findings | - | - |
| `WorldEdit` | WorldEdit: Towards Open-World Image Editing with a Knowledge-Informed Benchmark | ICLR 2026 | - | - |
| `Knowledge Visualization` | Knowledge Visualization: A Benchmark and Method for Knowledge-Intensive Text-to-Image Generation | 2026 | [2604.22302](https://arxiv.org/abs/2604.22302) | - |
| `RS-Gen` | RS-Gen: A Multi-Stage Agentic Framework for Reasoning and Search-Augmented Image Generation | 2026 | [2606.23221](https://arxiv.org/abs/2606.23221) | - |
| `GenAgent` | GenAgent: Scaling Text-to-Image Generation via Agentic Multimodal Reasoning | 2026 | [2601.18543](https://arxiv.org/abs/2601.18543) | - |
| `UniT` | UniT: Unified Multimodal Chain-of-Thought Test-time Scaling | 2026 | [2602.12279](https://arxiv.org/abs/2602.12279) | - |
| `MuRe` | Beyond Textual CoT: Interleaved Text-Image Chains with Deep Confidence Reasoning for Image Editing | ECCV 2026 | - | - |
| `ReasonEdit` | ReasonEdit: Towards Reasoning-Enhanced Image Editing Models | CVPR 2026 | - | - |
| `UMM Reflection` | Learning Native Reflection in Unified Models with Interleaved Reinforcement Learning | 2026 | [2609.35767](https://arxiv.org/abs/2609.35767) | - |
| `Interleaving Reasoning` | Interleaving Reasoning for Better Text-to-Image Generation | 2025 | [2509.06945](https://arxiv.org/abs/2509.06945) | - |

## 4. Evaluation

Evaluation of GVR should focus on **task-relevant correctness** rather than visual quality alone. The task taxonomy determines what must be checked; the capability bridges help identify which components contribute to task success.

### 4.1. Benchmarks

**Terminal-Supported: Discrete / Relational**

| Benchmark | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `GenPuzzle` | GenPuzzle: Benchmarking Visual Reasoning in Image Generation Models | 2026 | [2609.05902](https://arxiv.org/abs/2609.05902) | - |
| `RULER-Bench` | RULER-Bench: Probing Rule-based Reasoning Abilities of Next-level Video Generation Models for Vision Foundation Intelligence | 2025 | [2512.02622](https://arxiv.org/abs/2512.02622) | - |
| `V-ReasonBench` | V-ReasonBench: Toward Unified Reasoning Benchmark Suite for Video Generation Models | 2025 | [2511.16668](https://arxiv.org/abs/2511.16668) | - |
| `TiViBench` | TiViBench: Benchmarking Think-in-Video Reasoning for Video Generative Models | 2025 | [2511.13704](https://arxiv.org/abs/2511.13704) | - |
| `Video Models Start to Solve` | Video Models Start to Solve Chess, Maze, Sudoku, Mental Rotation, and Raven' Matrices | 2025 | [2512.05969](https://arxiv.org/abs/2512.05969) | [Code](https://github.com/hokindeng/VMEvalKit) |

**Terminal-Supported: Structured / Dense**

| Benchmark | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `RiGBench` | Thinking in Pictures: A Systematic Benchmark for Reasoning-driven Image Generation | 2026 | [2609.02864](https://arxiv.org/abs/2609.02864) | - |

**Trajectory-Supported: Process and Coherence**

| Benchmark | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `VWG-Bench` | From Evaluation to Enhancement: Benchmarking and Improving Think-with-Video Reasoning for Video Generative Models | ECCV 2026 | [2609.11242](https://arxiv.org/abs/2609.11242) | - |
| `VGI-Bench` | VGI-Bench: Probing Visual Intelligence in Video Generation Models | 2026 | [2608.19583](https://arxiv.org/abs/2608.19583) | - |
| `WorldReasonBench` | WorldReasonBench: Human-Aligned Stress Testing of Video Generators as Future World-State Predictors | 2026 | [2605.10434](https://arxiv.org/abs/2605.10434) | [Project](https://unix-ai-lab.github.io/WorldReasonBench) |
| `MME-CoF-Pro` | MME-CoF-Pro: Evaluating Reasoning Coherence in Video Generative Models with Text and Visual Hints | CVPR 2026 Findings | [2603.20194](https://arxiv.org/abs/2603.20194) | - |
| `VIPER` | Beyond the Last Frame: Process-aware Evaluation for Generative Video Reasoning | ACL 2026 | - | - |

**Physical Consistency**

| Benchmark | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `PAI-Bench` | PAI-Bench: A Comprehensive Benchmark For Physical AI | CVPR 2026 | - | - |
| `CRONOS` | CRONOS: Benchmarking Counterfactual Physical Consistency in Video Models | 2026 | [2605.23699](https://arxiv.org/abs/2605.23699) | - |
| `What-If World` | What-If World: A Causal Benchmark for General World Models in Embodied Scenarios | 2026 | [2605.27589](https://arxiv.org/abs/2605.27589) | - |
| `PhyGround` | PhyGround: Benchmarking Physical Reasoning in Generative World Models | 2026 | [2605.10806](https://arxiv.org/abs/2605.10806) | [Project](https://phyground.github.io) |
| `Physics-IQ Verified` | Physics-IQ Verified | 2026 | [2606.18943](https://arxiv.org/abs/2606.18943) | - |
| `Morpheus` | Evaluating Newtonian Mechanics in Video Generative Models with Real Physical Systems | ICML 2026 | [2504.02918](https://arxiv.org/abs/2504.02918) | - |
| `VideoScience-Bench` | Benchmarking Scientific Understanding and Reasoning for Video Generation using VideoScience-Bench | 2025 | [2512.02942](https://arxiv.org/abs/2512.02942) | [Code](https://github.com/hao-ai-lab/VideoScience) |
| `Apple-π` | Apple-π: Benchmarking Thinking with Video Towards Law-Grounded Physical Intelligence | 2026 | [2607.16401](https://arxiv.org/abs/2607.16401) | - |
| `PhysicsMind` | PhysicsMind: Sim and Real Mechanics Benchmarking for Physical Reasoning and Prediction in Foundational VLMs and World Models | 2026 | [2601.16007](https://arxiv.org/abs/2601.16007) | - |
| `SVBench` | SVBench: Evaluation of Video Generation Models on Social Reasoning | CVPR 2026 | - | - |
| `PhyWorldBench` | PhyWorldBench: A Comprehensive Evaluation of Physical Realism in Text-to-Video Models | 2025 | [2507.13428](https://arxiv.org/abs/2507.13428) | - |
| `VideoPhy-2` | VideoPhy-2: A Challenging Action-Centric Physical Commonsense Evaluation in Video Generation | ICLR 2026 | [2503.06800](https://arxiv.org/abs/2503.06800) | - |
| `T2VPhysBench` | T2VPhysBench: A First-Principles Benchmark for Physical Consistency in Text-to-Video Generation | 2025 | [2505.00337](https://arxiv.org/abs/2505.00337) | - |
| `Physics-IQ` | Do generative video models understand physical principles? | WACV 2026 | - | [Project](https://physics-iq.github.io) |
| `WorldBench` | WorldBench: Disambiguating Physics for Diagnostic Evaluation of World Models | 2026 | [2601.21282](https://arxiv.org/abs/2601.21282) | [Project](https://world-bench.github.io) |

**General reasoning suites** (cited in the survey's evaluation section): [Gen-ViRe](https://arxiv.org/abs/2511.13853) · [Thinking in Video](https://arxiv.org/abs/2607.17523) · [World Reasoning Arena](https://arxiv.org/abs/2603.25887) · [Demystifying Video Reasoning](https://arxiv.org/abs/2603.16870)

### 4.2. Reasoning Attribution

Task success does not establish where reasoning occurs. An external planner may determine the solution before generation; a verifier may improve the result without changing the generator's own capability. Evidence must come from interventions suited to each bridge:

- **Internalisation** — generalization to unseen tasks;
- **Plan-then-Render** — comparing predicted and ground-truth plans, separating planning from rendering;
- **Latent Transfer** — removing or replacing the transferred features;
- **Interleaving** — modifying intermediate visual states to test their influence on subsequent steps;
- **Verification** — comparing performance with and without feedback.

| Paper | Venue | arXiv | Project |
|---|---|---|---|
| Position: Your VLM May Not Be Thinking with Interleaved Images | ICML 2026 | - | - |
| UReason: Benchmarking the Reasoning Paradox in Unified Multimodal Models | 2026 | [2602.08336](https://arxiv.org/abs/2602.08336) | - |
| RealUnify: Do Unified Models Truly Benefit from Unification? A Comprehensive Benchmark | CVPR 2026 | - | - |

### 4.3. Diagnostic / Zero-Shot Analyses

| Model | Paper | Venue | arXiv | Project |
|---|---|---|---|---|
| `The Invisible Hand of Physics` | The Invisible Hand of Physics: When Video Diffusion Models Know More Than They Show | 2026 | [2606.05328](https://arxiv.org/abs/2606.05328) | - |
| `Intuitive Physics Probing` | How Do Video Foundation Models Encode Intuitive Physics? Probing Across Pretraining Paradigms | 2026 | [2606.09646](https://arxiv.org/abs/2606.09646) | - |
| `Spatial Pretraining Comparison` | Which Pretraining Paradigm Better Serves Spatial Intelligence? An Empirical Comparison of Vision-Language and Video Generation Models | 2026 | [2605.28132](https://arxiv.org/abs/2605.28132) | - |
| `Open-Source Editors` | Open-Source Image Editing Models Are Zero-Shot Vision Learners | 2026 | [2605.04566](https://arxiv.org/abs/2605.04566) | - |
| `Thinking with Video` | Thinking with Video: Video Generation as a Promising Multimodal Reasoning Paradigm | CVPR 2026 | - | - |
| `Video Models are Zero-Shot Learners` | Video models are zero-shot learners and reasoners | 2025 | [2509.20328](https://arxiv.org/abs/2509.20328) | - |
| `Demystifying Video Reasoning` | Demystifying Video Reasoning | 2026 | [2603.16870](https://arxiv.org/abs/2603.16870) | - |

## 5. Related Surveys

| Survey | Venue | arXiv | Focus |
|---|---|---|---|
| Multimodal Chain-of-Thought Reasoning: A Comprehensive Survey | 2025 | [2503.12605](https://arxiv.org/abs/2503.12605) | Multimodal CoT |
| Thinking with Images for Multimodal Reasoning | 2025 | [2506.23918](https://arxiv.org/abs/2506.23918) | Visual intermediates |
| Mind with Eyes: From Language Reasoning to Multimodal Reasoning | 2025 | [2503.18071](https://arxiv.org/abs/2503.18071) | Multimodal reasoning |
| Perception, Reason, Think, and Plan: A Survey on Large Multimodal Reasoning Models | 2025 | [2505.04921](https://arxiv.org/abs/2505.04921) | Multimodal reasoning models |
| Reasoning in Computer Vision: Taxonomy, Models, Tasks, and Methodologies | 2025 | [2508.10523](https://arxiv.org/abs/2508.10523) | Vision reasoning |
| Explain Before You Answer: A Survey on Compositional Visual Reasoning | 2025 | [2508.17298](https://arxiv.org/abs/2508.17298) | Compositional reasoning |
| Towards Visual Chain-of-Thought Reasoning: A Comprehensive Survey | 2026 | - | Visual CoT |
| Revealing the Seen, Imagining the Beyond: A Survey of Image-Grounded CoT Reasoning in MLLMs | ACL 2026 | - | Image-grounded CoT |
| Understanding World or Predicting Future? A Comprehensive Survey of World Models | ACM Computing Surveys | - | World models |
| Video Generation Models as World Models: Efficient Paradigms, Architectures and Algorithms | 2026 | [2603.28489](https://arxiv.org/abs/2603.28489) | Video world models |
| A Definition and Roadmap for World Models | 2026 | [2607.06401](https://arxiv.org/abs/2607.06401) | World model roadmap |
| A Survey on Multimodal Large Language Models | Nat. Sci. Review 2024 | - | MLLMs |


