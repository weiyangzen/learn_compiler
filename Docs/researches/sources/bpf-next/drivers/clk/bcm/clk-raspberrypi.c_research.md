# Research: sources/bpf-next/drivers/clk/bcm/clk-raspberrypi.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-raspberrypi.c`
- Purpose: firmware-backed CCF driver for Raspberry Pi clocks whose rates/states are controlled via mailbox firmware rather than direct register programming.
- Important symbols/configuration: `raspberrypi_clk_variant` policy table keyed by firmware clock IDs, mailbox wrapper `raspberrypi_clock_property()`, CCF ops `raspberrypi_firmware_clk_ops`, clock discovery via `RPI_FIRMWARE_GET_CLOCKS`, and probe/remove lifecycle.
- Dependencies: Raspberry Pi firmware interface (`rpi_firmware_property`, `devm_rpi_firmware_get`), platform driver framework, CCF, DT/provider APIs.
- Integration role: bridges firmware clock IDs into named CCF clocks, optionally exports some via `clkdev` (notably ARM clock as `"cpu0"`), and spawns a `raspberrypi-cpufreq` platform device.
- Risks: rate rounding is delegated to firmware while `determine_rate` is only heuristic; `unprepare` intentionally changes rate before disabling to force power savings because firmware “disable” is insufficient; discovery trusts firmware-provided IDs and parents but only exports selected variants.
- Study notes: the interesting part is policy, not clock math. Variant flags like `minimize`, `maximize`, `min_rate`, and `CLK_IS_CRITICAL` encode platform-specific safety/workaround behavior.
