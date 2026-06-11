# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tdc_batch.py

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tdc_batch.py`
Purpose: generator for tc batch files containing many flower filter commands. Important configuration knobs are `--number`, `--handle_start`, `--skip_sw`, `--share_action`, `--prio`, `--operation`, and `--mac_prefix`; helper formatters build `add`, `replace`, or `del` lines over a generated MAC space. Integration role: supports scalability/performance or stress testing workflows that need large deterministic filter batches. Risks/study notes: the script opens the output file eagerly and exits from inside nested loops; command strings are unescaped plain text, and `--prio` semantics are inverted from the help text in practice (`""` when per-filter prio requested).
