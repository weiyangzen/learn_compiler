# Research: sources/bpf-next/tools/testing/selftests/rust/test_probe_samples.sh

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/rust/test_probe_samples.sh`
Purpose: verifies that sample Rust kernel modules can be probed and removed. Key symbols/config: sources `ktap_helpers.sh`, tests `rust_minimal` and `rust_print`, uses `modprobe -n -q` for existence checks and `modprobe/-r` for load/unload. Dependencies/integration: depends on installed modules under `/lib/modules/$(uname -r)` and KTAP helper functions for result reporting. Risks/study notes: requires sufficient privilege and matching kernel/module installation; success only proves module insertion/removal, not functional behavior.
