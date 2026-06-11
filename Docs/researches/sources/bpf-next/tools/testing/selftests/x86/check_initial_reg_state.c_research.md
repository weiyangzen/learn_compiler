# Research: sources/bpf-next/tools/testing/selftests/x86/check_initial_reg_state.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/check_initial_reg_state.c`
- Purpose: verifies the initial general-purpose register and flags state at process entry, before libc startup clobbers anything.
- Important symbols/config: custom assembly entrypoint `real_start`; globals `ax..flags`, plus `r8..r15` on x86_64; Makefile links statically with `-ereal_start`.
- Dependencies: linker support for custom entry symbol and static build; architecture-specific inline assembly.
- Integration role: tests kernel `execve` ABI guarantees around zeroed GPRs and `FLAGS == 0x202`.
- Risks: correctness depends heavily on special link flags and avoiding dynamic loader side effects; output only diagnoses register mismatches, not root cause.
- Study notes: `sp` is expected nonzero and serves as a build-sanity check.
