# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/subprogs.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/subprogs.c`
- Purpose: validates basic BPF subprogram behavior and robustness while `bpf_jit_harden` is toggled concurrently.
- Important symbols: `toggle_jit_harden()` flips `/proc/sys/net/core/bpf_jit_harden` between `2` and `0`; `test_subprogs_alone()` attaches and checks four BSS results; `test_subprogs_with_jit_harden_toggling()` repeatedly opens/loads the skeleton during toggling.
- Dependencies: `test_subprogs.skel.h`, `test_subprogs_unused.skel.h`, procfs write access, pthreads.
- Integration role: mixes functional subprog verification with a loader-stability stress scenario.
- Risks/study notes: sysctl writes require privileges and mutate global system state during the test; the toggler has no failure checks on `write()`.
