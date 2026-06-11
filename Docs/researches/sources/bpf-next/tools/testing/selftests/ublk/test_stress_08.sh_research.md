# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_08.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_08.sh`
Purpose: stress device removal in a feature set that requires `ZERO_COPY`, `AUTO_BUF_REG`, and `BATCH_IO`. Important variants: `-b`, `--auto_zc -b`, and `-z --auto_zc --auto_zc_fallback -b`. Integration role: validates batch I/O under auto-registration and fallback paths. Risks/study notes: skips aggressively if any required feature is absent, so coverage depends heavily on kernel/server capability exposure.
