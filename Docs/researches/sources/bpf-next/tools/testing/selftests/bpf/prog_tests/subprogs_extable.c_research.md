# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/subprogs_extable.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/subprogs_extable.c`
- Purpose: tests that subprograms using exception-table style handling load, attach, run, and can be detached cleanly.
- Important symbols: `read_sz = 456` is the trigger input; after attach, `trigger_module_test_read()` should cause at least one program to set `bss->triggered`.
- Dependencies: `test_subprogs_extable.skel.h` and `bpf_testmod`.
- Integration role: simple integration test around subprogram exception-table machinery.
- Risks/study notes: only validates “some program ran”, not detailed control-flow or exception behavior.
