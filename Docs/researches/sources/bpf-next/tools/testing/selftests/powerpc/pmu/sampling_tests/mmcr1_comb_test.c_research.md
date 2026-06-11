# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr1_comb_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr1_comb_test.c`
Purpose: verifies sampled MMCR1 `comb` field matches the raw event encoding. Important symbols/config: event `0x46880`, LL/SC workload `thirty_two_instruction_loop_with_ll_sc()`, and `EV_CODE_EXTRACT(..., comb)` vs `get_mmcr1_comb()`. Integration role: checks event-decoder to MMCR1 programming fidelity. Risks/study notes: LL/SC-heavy workload is deliberate because combine semantics matter for that event.
