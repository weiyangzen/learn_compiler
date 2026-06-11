# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_03.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_03.sh`
Purpose: zero-copy variant of “I/O plus remove device” stress. Important gates: skips unless `_have_feature "ZERO_COPY"`; optional branches for `AUTO_BUF_REG` and `PER_IO_DAEMON`; flags under test include `-z`, `--auto_zc`, `--auto_zc_fallback`, `--nthreads 8`, and `--per_io_tasks`. Integration role: matrix test over multiple zero-copy modes and daemon threading models. Risks/study notes: high combinatorial coverage but failures may be hard to attribute because multiple background jobs run simultaneously in each mode.
