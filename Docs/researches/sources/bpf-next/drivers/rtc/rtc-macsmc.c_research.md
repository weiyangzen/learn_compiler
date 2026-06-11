# Research: sources/bpf-next/drivers/rtc/rtc-macsmc.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-macsmc.c`
- Purpose: Apple SMC-backed RTC driver that derives wall clock from a 48-bit 32.768kHz SMC counter plus an NVMEM-stored offset.
- Important symbols/configuration: `RTC_BYTES=6`, `RTC_SEC_SHIFT=15`, `rtc_offset` NVMEM cell, signed 48-bit counter math using `sign_extend64`.
- Dependencies/integration: Apple SMC MFD API (`apple_smc_read`), nvmem consumer API, RTC core, DT node presence required even though MFD may instantiate the device unconditionally.
- Risks/study notes: write path does not set hardware time directly, only updates the offset so the desired second “begins now”; read path requires `rtc_offset` cell length >= 6 bytes; range is derived from sign-extended 48-bit counter width rather than conventional 32/64-bit RTC limits.
