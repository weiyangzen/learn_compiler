# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/static_linked.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/static_linked.c`
- Purpose: smoke test for statically linked BPF code/data resolution through skeleton rodata/data sections.
- Important symbols: sets `rovar1` and `rovar2` before load, attaches the program, triggers via `usleep(1)`, then checks computed `data->var1` and `data->var2`.
- Dependencies: `test_static_linked.skel.h`.
- Integration role: validates that statically linked pieces in the BPF object see expected constants and update writable data as intended.
- Risks/study notes: very compact and entirely dependent on unseen BPF-side arithmetic; failure only exposes final numbers.
