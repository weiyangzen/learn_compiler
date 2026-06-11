# Research: sources/bpf-next/drivers/ptp/ptp_s390.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_s390.c`
- Purpose: registers two read-only PTP clocks on s390: one backed by STCKE and one by QPT/PTFF.
- Important symbols/config: `ptp_s390_stcke_info`, `ptp_s390_qpt_info`, conversion helpers from TOD/EITOD to `timespec64`, and crosststamp support only for the STCKE-backed clock.
- Dependencies: s390 STP/TOD architecture instructions (`store_tod_clock_ext`, `ptff`), PTP core, and `ptp_private.h`.
- Integration role: module init registers both clocks globally without any device instance; exit unregisters both.
- Risks: all adjustment and set operations return `-EOPNOTSUPP`; STCKE reads depend on `stp_enabled()`, while QPT assumes `ptff()` availability through architecture support.
- Study notes: this is a pure architecture adapter, not a bus driver; it demonstrates PHC registration without a backing `struct device`.
