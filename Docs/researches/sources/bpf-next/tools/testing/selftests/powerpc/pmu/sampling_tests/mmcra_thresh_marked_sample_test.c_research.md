# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_thresh_marked_sample_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_thresh_marked_sample_test.c`
Purpose: broad MMCRA validation for threshold select/start/stop, marked bit, random-sample eligibility, sample mode, and SDAR mode. Important symbols/config: event `0x35340401e0` and multiple `EV_CODE_EXTRACT()` vs `get_mmcra_*()` comparisons from sampled `MMCRA`. Integration role: most comprehensive single-file MMCRA programming check in this subset. Risks/study notes: because it validates many fields at once, a failure needs follow-up to isolate decode vs sampling-path issues.
