# Research: sources/bpf-next/arch/sh/boards/mach-highlander/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/setup.c`
Purpose: common Highlander machine-vector and device bring-up for multiple board variants. Important symbols/configuration: platform devices for USB host/peripheral, CF IDE, heartbeat, AX88796, NOR flash, SMBus, and optional trapped-I/O CF mediation; `highlander_setup()` prints board/FPGA version, enables clocks, powers SD on R7780RP, and sets `pm_power_off`; `highlander_init_irq()` pulls an `irl2irq` map from the variant IRQ file and installs IRL demux. Dependencies/integration: spans SH clock framework, `clkdev`, trapped I/O, I2C board info, board-detection helpers (`mach_is_*`), and machine-vector hooks. Risks/study: board-specific behavior is spread across compile-time config and runtime board ID checks; the CF “trapped I/O” workaround is important because drivers expect 8-bit ATA ops on a 16-bit-only bus.
