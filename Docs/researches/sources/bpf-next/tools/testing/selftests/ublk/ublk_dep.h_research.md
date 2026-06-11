# Research: sources/bpf-next/tools/testing/selftests/ublk/ublk_dep.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/ublk_dep.h`
Purpose: compatibility shim for ublk selftests against older kernel headers. Important symbols: fallback ioctl numbers `UBLK_U_IO_REGISTER_IO_BUF` and `UBLK_U_IO_UNREGISTER_IO_BUF`, plus feature flags `UBLK_F_USER_RECOVERY_FAIL_IO` and `UBLK_F_ZONED`. Integration role: keeps userspace tests/builds working when the host header set lags the test sources. Risks/study notes: these fallback values must remain numerically aligned with kernel ABI; drift would silently corrupt ioctl/feature behavior.
