# Research: sources/bpf-next/tools/unittests/test_kdoc_parser.py

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/unittests/test_kdoc_parser.py`
- Purpose: comprehensive dynamic test driver for kernel-doc parsing and output generation from the YAML corpus, plus helper classes for whitespace-normalized comparisons.
- Important symbols/config: `GenerateKdocItem.run_test()` patches `open()` to feed source strings into `KernelDoc.parse_kdoc()` and compares produced `KdocItem`s; `gen_output()` normalizes timestamps/whitespace for `ManFormat` and `RestFormat`; `KernelDocDynamicTests.create_tests()` converts YAML entries into parser, source-to-output, and symbol-to-output unit methods at import time.
- Dependencies/integration: imports `yaml`, `KernelDoc`, `KdocItem`, `KdocConfig`, output formatters, and `CTransforms`; this is the core linkage between YAML fixtures and the Python kernel-doc implementation.
- Risks/study notes: dynamic method creation at import time means malformed YAML can break test discovery early; whitespace cleanup is intentionally lossy, so formatting regressions narrower than the normalization rules may escape detection.
