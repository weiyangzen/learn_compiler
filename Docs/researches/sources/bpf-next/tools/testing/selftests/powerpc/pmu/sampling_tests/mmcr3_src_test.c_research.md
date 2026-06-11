# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr3_src_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr3_src_test.c`
Purpose: validates MMCR3 source-field programming on ISA 3.1. Important symbols/config: event `0x1340000001c040`, LL/SC workload, sampled `MMCR3`, and `EV_CODE_EXTRACT(..., mmcr3_src)` vs `get_mmcr3_src()`. Integration role: end-to-end coverage for a field that is reserved on older hardware. Risks/study notes: very dependent on `init_ev_encodes()` setting the right field masks for POWER10/11.
