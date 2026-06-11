# Research: sources/bpf-next/drivers/rtc/rtc-pl031.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pl031.c`
- Purpose: AMBA RTC driver for ARM PrimeCell `PL031` plus STMicro variants, with vendor-specific time/alarm formats, optional “clockwatch,” and wake-capable alarm IRQ support.
- Important symbols/config: `struct pl031_vendor_data` selects ops, range, IRQ flags, and ST quirks; `pl031_stv2_tm_to_time()` / `pl031_stv2_time_to_tm()` convert the ST v2 packed calendar/year format.
- Dependencies: AMBA bus, MMIO, RTC core, PM wake IRQ helpers.
- Integration role: `pl031_probe()` duplicates variant ops, enables the block, applies ST weekday-reset correction, registers the RTC, and wires the single IRQ into `pl031_interrupt()`.
- Risks: behavior varies materially by AMBA ID, not just compatible name; ST v2 uses a shared IRQ and special suspend flags, so debugging alarm issues requires knowing which vendor table was selected. Alarm is the only interrupt surfaced even though ST blocks also define periodic timer registers.
- Study notes: the ST v2 path supports years `0000..9999`, unlike the original 32-bit-seconds variants. The weekday-fix logic for `2000-01-01` is a notable hardware workaround.
