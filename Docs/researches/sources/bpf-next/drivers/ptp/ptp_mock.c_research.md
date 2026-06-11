# Research: sources/bpf-next/drivers/ptp/ptp_mock.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_mock.c`
- Purpose: mock PTP hardware clock implementation for virtual devices, built on `timecounter/cyclecounter` over `ktime_get_raw_ns()`.
- Important symbols/config: fixed-point tuning constants (`MOCK_PHC_CC_SHIFT`, `MOCK_PHC_CC_MULT`, `MOCK_PHC_FADJ_*`), `struct mock_phc`, and worker refresh interval (`HZ * 5`) to prevent `timecounter` overflow constraints from being exceeded.
- Dependencies: PTP core, `linux/ptp_mock.h`, timecounter/cyclecounter APIs, and module-exported helper entry points.
- Integration role: exported `mock_phc_create()`, `mock_phc_destroy()`, and `mock_phc_index()` let other virtual drivers embed a controllable PHC without real hardware.
- Risks: `adjfine`/`settime`/`adjtime` are purely software effects relative to `CLOCK_MONOTONIC_RAW`; refresh worker is required to keep large cycle deltas safe; no crosststamp support is provided.
- Study notes: unlike the virtual clock wrapper in `ptp_vclock.c`, this is a standalone PHC object intended for other drivers to instantiate directly.
