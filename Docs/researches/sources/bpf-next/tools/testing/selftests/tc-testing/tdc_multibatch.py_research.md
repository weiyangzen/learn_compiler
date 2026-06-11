# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tdc_multibatch.py

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tdc_multibatch.py`
Purpose: thin wrapper that repeatedly invokes `tdc_batch.py` to generate multiple batch files. Important options are `num_filters`, `num_files`, `operation`, `file_prefix`, `duplicate_handles`, `handle_start`, and `mac_prefix`; it increments handle ranges unless duplication is requested. Integration role: batch-generation convenience for large-scale tc stress workflows. Risks/study notes: uses `os.system()` with interpolated shell strings, so quoting is weak; failures from child invocations are not checked.
