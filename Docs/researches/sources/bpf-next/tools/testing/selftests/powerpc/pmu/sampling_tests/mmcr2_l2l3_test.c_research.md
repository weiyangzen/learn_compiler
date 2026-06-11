# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr2_l2l3_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr2_l2l3_test.c`
Purpose: checks MMCR2 `l2l3` field for an ISA 3.1 event encoding. Important symbols/config: ISA 3.1 gate, event `0x010000046080`, sparse memory workload, and `EV_CODE_EXTRACT(..., l2l3)` vs `get_mmcr2_l2l3()`. Integration role: validates newer L2/L3 selector programming via sampled SPR state. Risks/study notes: only meaningful on newer hardware where `get_mmcr2_l2l3()` is implemented.
