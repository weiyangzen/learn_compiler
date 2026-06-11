# Research: sources/bpf-next/drivers/watchdog/aspeed_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/aspeed_wdt.c`
- Purpose: Aspeed BMC watchdog driver family covering AST2400/2500/2600/2700 with SoC-specific reset routing, external pulse configuration, optional pretimeout IRQs, and boot-source interaction.
- Important symbols/config: per-SoC `struct aspeed_wdt_config` describes reset-width field layout, pretimeout bit placement, and SCU reset-status semantics. Control register bits govern reset mode, external signal, secondary boot, and 1 MHz clocking.
- Hardware behavior: `aspeed_wdt_enable` rewrites control/reload/restart atomically enough for this hardware; `set_pretimeout` programs interrupt threshold bits into the control register when supported. Restart uses a short 128 ms timeout and waits 1 s.
- Dependencies/integration: DT compatibles select config tables; syscon lookup is used to read/clear reset cause from the SCU; optional IRQ registration enables `WDIOF_PRETIMEOUT`; sysfs group `access_cs0` is conditionally exposed for alternate-boot recovery behavior.
- Risks: this driver multiplexes many SoC variants and boot/reset policies, so DT properties materially change semantics (`aspeed,reset-type`, `aspeed,external-signal`, `aspeed,alt-boot`, `aspeed,reset-mask`, pulse polarity/drive). Reset-width writes on newer SoCs require “magic” top-byte encodings, making accidental register writes hazardous.
- Study notes: `aspeed_wdt_update_bootstatus` is a key integration point because watchdog expiration can alter boot-source mapping, not just reset cause.
