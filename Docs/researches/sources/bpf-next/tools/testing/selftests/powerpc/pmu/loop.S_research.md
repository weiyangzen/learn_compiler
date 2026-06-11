# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/loop.S

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/loop.S`
Purpose: synthetic PowerPC instruction loops used to trigger PMU overflows with predictable instruction mixes. Important symbols/config: `thirty_two_instruction_loop` (tight 32-ish instruction loop) and `thirty_two_instruction_loop_with_ll_sc` (includes `ldarx/stdcx.` retry path). Integration role: reusable low-level workloads for sampling tests that need stable PMU state. Risks/study notes: exact instruction-count assumptions matter to tests; the LL/SC loop includes retry behavior, so contention could perturb counts.
