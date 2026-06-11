# Research: sources/bpf-next/drivers/rtc/rtc-m41t93.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-m41t93.c`
- Purpose: SPI RTC driver for ST M41T93 with read/set time only.
- Important symbols/configuration: multi-byte write burst starting at register 0, century encoding in `CENT_HOUR`, status bits `ST`, `OF`, `BL`, `HT`.
- Dependencies/integration: SPI core and RTC core only; no alarm or NVMEM support visible.
- Risks/study notes: `get_time()` clears `HT` on read and warns if `OF` or `BL` are set; `set_time()` rejects pre-2000 dates and contains oscillator-failure recovery by toggling `ST`; probe sanity-checks weekday register upper bits.
