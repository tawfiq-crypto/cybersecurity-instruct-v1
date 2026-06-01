# Sentinelle Cybersecurity Instruct Dataset v1

## Dataset Description
Synthetic instruction-following dataset for fine-tuning LLMs on cybersecurity compliance topics.
Covers CMMC 2.0, NIST SP 800-171, SOC2 Type II, and related frameworks.

## Dataset Statistics
- **Total pairs**: 30
- **Format**: JSONL (instruction, input, output)
- **Language**: English
- **Domain**: Cybersecurity Compliance

## Usage
```python
from datasets import load_dataset
ds = load_dataset("sentinelle-ai/cybersecurity-instruct-v1")
```

## License
Creative Commons Attribution 4.0 International (CC BY 4.0)

## Citation
```
@dataset{sentinelle2026cybersec,
  title={Sentinelle Cybersecurity Instruct Dataset},
  author={Sentinelle Systems},
  year={2026},
  url={https://huggingface.co/datasets/sentinelle-ai/cybersecurity-instruct-v1}
}
```

## Pricing
Available for commercial use. Premium version with 10,000+ pairs: $299 via Sentinelle Systems.
