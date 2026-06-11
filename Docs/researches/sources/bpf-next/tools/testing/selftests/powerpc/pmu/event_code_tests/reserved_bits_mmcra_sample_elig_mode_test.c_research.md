# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/reserved_bits_mmcra_sample_elig_mode_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/reserved_bits_mmcra_sample_elig_mode_test.c`
Purpose: verifies reserved MMCRA random-sampling mode values are rejected. Important symbols/config: explicit raw encodings for reserved SM values plus generation-specific reserved value `0x10` (POWER10/11) or `0xC` (POWER9). Integration role: targeted validation of PMU sampling-mode input sanitization. Risks/study notes: uses repeated one-off opens rather than a table, so adding/removing reserved values requires manual edits.
