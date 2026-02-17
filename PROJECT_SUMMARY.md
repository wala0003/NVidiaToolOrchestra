# ToolOrchestra Project Summary

## Overview

ToolOrchestra is a cutting-edge research project from NVIDIA that introduces a method for training small orchestrator models that efficiently coordinate the use of intelligent tools. The Orchestrator-8B model achieves state-of-the-art performance on complex, multi-turn agentic tasks while being significantly more efficient than larger language models like GPT-5.

## Key Achievements

- **Performance**: Orchestrator-8B outperforms GPT-5 on HLE with a score of 37.1% vs GPT-5's 35.1%
- **Efficiency**: 2.5x more efficient than GPT-5 while achieving superior results
- **Cost**: Uses only ~30% of the cost of GPT-5 on τ2-Bench and FRAMES benchmarks

## Project Structure

### Core Components

- **LLM_CALL.py** - Central interface for LLM service calls, supporting vllm and OpenAI
- **training/** - Training pipeline for the orchestrator models
  - `resume_h100.py` - Main training script for H100 GPUs
  - `rollout/` - Rollout environment for reinforcement learning
- **evaluation/** - Comprehensive evaluation framework
  - `run_hle.py` - HLE benchmark evaluation
  - `run_frames.py` - FRAMES benchmark evaluation
  - `tau2-bench/` - τ2-Bench benchmark integration
  - `tools.json` - Tool definitions and configurations
  - `examples.json` - Example tasks for evaluation
- **data_synthesis/** - Automatic pipeline for synthesizing training data at scale
- **assets/** - Project assets (figures, diagrams)

### Configuration & Documentation

- **README.md** - Main documentation and setup instructions
- **CONTRIBUTING.md** - Contribution guidelines
- **requirements.txt** - Python dependencies
- **LICENSE** - Apache 2.0 license
- **THIRD_PARTY_NOTICES.md** - Third-party acknowledgments

## Technical Approach

### Training Methodology

The Orchestrator is trained using end-to-end reinforcement learning with three optimization objectives:
1. **Outcome Rewards** - Task completion quality
2. **Efficiency Rewards** - Resource and cost optimization
3. **Preference Rewards** - User preference alignment

### Tool Integration

The orchestrator coordinates a diverse tool ecosystem:
- **Basic Tools**: Web search, code interpreter
- **Specialized LLMs**: Coding models, math models
- **Generalist LLMs**: GPT-5, Llama-Nemotron-Ultra-253B, Claude Opus 4.1

### Multi-turn Agent Architecture

The orchestrator operates in multiple turns, alternating between:
1. Reasoning about the task
2. Calling appropriate tools/models
3. Evaluating results and planning next steps

## Setup & Deployment

### Environment Requirements

- Python 3.12
- CUDA 12.1 compatible GPU (H100 recommended for training)
- PyTorch 2.4.0+
- Transformers, vLLM, FastAPI for model serving

### Key Environment Variables

- `INDEX_DIR` - Path to training index files
- `CHECKPOINT_PATH` - Path to model checkpoints
- `HF_HOME` - HuggingFace cache directory
- `REPO_PATH` - Repository root path
- `CKPT_DIR` - Checkpoint directory
- `TAVILY_KEY` - API key for web search functionality

## Evaluation Benchmarks

1. **HLE** - Comprehensive agentic task benchmark
2. **FRAMES** - Multi-step reasoning and planning benchmark
3. **τ2-Bench** - Complex reasoning and tool orchestration benchmark

## Research Papers & Resources

- **Paper**: [ArXiv:2511.21689](https://arxiv.org/abs/2511.21689)
- **Model**: [Orchestrator-8B on HuggingFace](https://huggingface.co/nvidia/Orchestrator-8B)
- **Dataset**: [ToolScale Dataset on HuggingFace](https://huggingface.co/datasets/nvidia/ToolScale)
- **Website**: [NVIDIA Research Lab](https://research.nvidia.com/labs/lpr/ToolOrchestra/)

## Customization Points

The project is designed with several extension points:

1. **LLM Services** - Modify `get_llm_response()` in LLM_CALL.py to support additional services
2. **Prompts** - Update prompt templates in eval_hle.py (lines 455-458) and eval_frames.py (lines 506-509)
3. **Tool Set** - Modify tools.json and `call_tool()` function in eval_hle.py
4. **Training Configuration** - Experiment settings in training/resume_h100.py
5. **Data Synthesis** - Automatic pipeline in data_synthesis/ directory

## Key Authors

The project is led by a collaboration between NVIDIA and The University of Hong Kong, with contributions from:
- Hongjin Su, Shizhe Diao, Ximing Lu, Mingjie Liu, Jiacheng Xu, Xin Dong, Yonggan Fu, Peter Belcak, Hanrong Ye, Hongxu Yin, Yi Dong, Evelina Bakhturina, Tao Yu, Yejin Choi, Jan Kautz, Pavlo Molchanov

## License

Apache 2.0 - See LICENSE file for details

## Getting Started

1. Clone the repository
2. Set up the appropriate conda environment (see README.md)
3. Download required datasets and checkpoints from HuggingFace
4. Run evaluation scripts or training pipeline as needed
5. Apply for Tavily API key for web search functionality

---

For detailed setup instructions and usage guidelines, refer to README.md and CONTRIBUTING.md.
