# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_09.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_09.sh`
Purpose: daemon-kill counterpart to `_08` for batch I/O capable zero-copy configurations. Important symbols: same feature gates plus `run_io_and_kill_daemon`; target mix includes a stripe case without explicit `-z`/`--auto_zc_fallback`. Integration role: crash-path coverage for batched request handling. Risks/study notes: flag asymmetry across targets suggests this is intended as broad stress rather than normalized comparison.
