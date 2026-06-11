# Research: sources/bpf-next/drivers/firmware/samsung/exynos-acpm-dvfs.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm-dvfs.c`
- Purpose: ACPM DVFS helper layer for set/get clock rate requests over ACPM mailbox transport.
- Important symbols: bitfields `ACPM_DVFS_ID`, `ACPM_DVFS_REQ_TYPE`; helpers `acpm_dvfs_init_set_rate_cmd()`, `acpm_dvfs_init_get_rate_cmd()`, public `acpm_dvfs_set_rate()` / `acpm_dvfs_get_rate()`.
- Dependencies/integration: builds `struct acpm_xfer` messages and delegates to `acpm_do_xfer()` from the ACPM core; rates are encoded in kHz (`HZ_PER_KHZ` conversions).
- Risks: protocol format is implicit in magic word positions (`cmd[0..3]`); `get_rate` returns `0` on transport failure, which can collapse error vs valid zero-rate semantics.
- Study notes: short file; the only real logic is command packing and unit conversion.
