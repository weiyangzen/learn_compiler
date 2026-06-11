# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/obj_name.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/obj_name.c`
- Purpose: low-level syscall test for BPF object name validation on program load and map create.
- Important symbols/config: `tests[]` enumerates accepted/rejected names, including empty, max-length, overlong, and newline-containing names; directly populates `union bpf_attr.prog_name` and `.map_name` before invoking `__NR_bpf`.
- Dependencies/integration: uses raw syscalls and a trivial 2-insn program, with no libbpf skeleton involvement.
- Risks/study notes: useful ABI-level test because it bypasses libbpf validation and checks kernel syscall behavior directly.
