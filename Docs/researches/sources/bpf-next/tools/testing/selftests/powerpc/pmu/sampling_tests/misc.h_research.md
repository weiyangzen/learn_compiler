# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.h`
Purpose: shared constants, globals, field-extraction macro, helper declarations, and register-field accessors for MMCR/MMCRA decoding. Important symbols/config: `POWER9/10/11`, `PERF_POWER{9,10,11}_MASK`, `EV_CODE_EXTRACT(x, y)`, declarations from `misc.c`, and many inline `get_mmcr*/get_mmcra_*` helpers. Integration role: the “decode vocabulary” used by sampling tests to compare sampled SPR values with event encodings. Risks/study notes: correctness depends on `misc.c` having initialized the global masks/shifts first.
