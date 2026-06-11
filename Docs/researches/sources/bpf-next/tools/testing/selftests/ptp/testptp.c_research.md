# Research: sources/bpf-next/tools/testing/selftests/ptp/testptp.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptp/testptp.c`
- Purpose: large userspace exerciser for the Linux PTP clock ioctl and clock API surface.
- Important symbols: CLI option parser in `main`; wrappers/helpers `clock_adjtime()` fallback, `get_clockid(fd)`, `ppb_to_scaled_ppm()`, `pctns()`, `do_flag_test()`. Supports capability queries, time/frequency/phase adjustments, EXTS timestamps, perout, PPS, pin configuration, system offset ioctls, cross timestamps, and debugfs mask channel enablement.
- Dependencies/integration: relies on `/dev/ptp*`, `linux/ptp_clock.h`, `clock_gettime/clock_settime/clock_adjtime`, many PTP ioctls, and `-lrt`.
- Risks/study notes: mixes test and diagnostic utility roles; most operations print errors rather than asserting. The interactive `-F` path intentionally keeps the device open for external debugfs verification.
