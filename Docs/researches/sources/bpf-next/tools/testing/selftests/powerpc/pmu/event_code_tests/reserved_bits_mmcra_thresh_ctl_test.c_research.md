# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/reserved_bits_mmcra_thresh_ctl_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/reserved_bits_mmcra_thresh_ctl_test.c`
Purpose: checks reserved MMCRA threshold start/stop patterns (`0b11110000/0b00001111`) are rejected. Important symbols/config: two raw encodings `0xf0340401e0` and `0x0f340401e0`. Integration role: narrow validation of reserved threshold-control encodings. Risks/study notes: compact and clear, but only covers two explicit reserved patterns.
