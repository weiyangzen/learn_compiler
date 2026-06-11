# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/invalid_event_code_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/invalid_event_code_test.c`
Purpose: checks reserved raw-event bits are rejected on POWER9 but accepted on ISA 3.1 when those bits became meaningful. Important symbols/config: `EventCode_1` (MMCR3 bits), `EventCode_2` (radix scope qual), ISA split via `have_hwcap2(PPC_FEATURE2_ARCH_3_1)`. Integration role: regression coverage for generation-specific event decode rules. Risks/study notes: `EventCode_3` is defined but unused in the visible file.
