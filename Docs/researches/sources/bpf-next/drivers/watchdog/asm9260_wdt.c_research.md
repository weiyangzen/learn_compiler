# Research: sources/bpf-next/drivers/watchdog/asm9260_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/asm9260_wdt.c`
- Purpose: watchdog driver for the Alphascale ASM9260 with selectable timeout action modes.
- Important symbols/config: watchdog mode bits in `HW_WDMOD`, timer constant/value/feed registers, fixed clock target `CLOCK_FREQ = 1 MHz`, and DT property `"alphascale,mode"` selecting `hw`, `sw`, or `debug`.
- Hardware behavior: feed sequence is fixed `0xaa` then `0x55`. Disabling is impossible directly, so `asm9260_wdt_disable` resets the watchdog block via reset controller. For software-reset mode the IRQ handler escalates to `asm9260_wdt_sys_reset`.
- Dependencies/integration: two clocks (`mod`, `ahb`), exclusive reset control `"wdt_rst"`, optional IRQ, watchdog core registration with restart handler semantics embedded in `watchdog_ops.restart`.
- Risks: timeout range depends on actual clock rate after divider; wrong clock setup invalidates time calculations. Non-hardware-reset modes rely on interrupt delivery. `asm9260_wdt_sys_reset` intentionally writes a bad feed pattern after a valid one to force reset, which is a hardware-specific sequence worth preserving exactly.
- Study notes: this driver uses `devm_add_action_or_reset` to pair clock enables with cleanup, a good pattern for resource hygiene.
