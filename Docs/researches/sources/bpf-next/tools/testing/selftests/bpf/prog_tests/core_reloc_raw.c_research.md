# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_reloc_raw.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_reloc_raw.c`
- Purpose: direct-syscall negative test for CO-RE relocations that libbpf would normally sanitize earlier. It builds raw BTF, raw instructions, func info, and a bad `bpf_core_relo` pointing to nonexistent type ID `100500`, then expects verifier rejection.
- Dependencies/integration: uses `bpf_btf_load()`, `sys_bpf_prog_load()`, internal libbpf headers, and explicit verifier logs. Risks/study notes: useful for studying raw `union bpf_attr` fields for `prog_btf_fd`, `func_info`, and `core_relos`; the test assertion is substring-based on verifier output.
