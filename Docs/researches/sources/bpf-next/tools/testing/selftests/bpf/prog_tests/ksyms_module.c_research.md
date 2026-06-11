# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ksyms_module.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ksyms_module.c`
Purpose: verifies module ksym relocation from both normal and light skeleton loaders. Important symbols are `test_ksyms_module_lskel()` and `test_ksyms_module_libbpf()`, each test-running the `load` program and expecting `out_bpf_testmod_ksym == 42`. Dependencies: `env.has_testmod`, two skeleton variants, and `pkt_v4` input. Risks/study notes: pure loader-parity test; no attach phase is needed because the BPF program is invoked with `bpf_prog_test_run_opts()`.
