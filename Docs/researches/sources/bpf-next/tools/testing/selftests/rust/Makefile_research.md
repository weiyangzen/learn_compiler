# Research: sources/bpf-next/tools/testing/selftests/rust/Makefile

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/rust/Makefile`
Purpose: declares the Rust selftest shell driver as a kselftest program. Key symbols/config: `TEST_PROGS += test_probe_samples.sh`; `include ../lib.mk` supplies install/run rules. Integration: this directory contributes only a script-level test, not compiled binaries. Study note: no Rust compilation happens here; it validates prebuilt sample modules.
