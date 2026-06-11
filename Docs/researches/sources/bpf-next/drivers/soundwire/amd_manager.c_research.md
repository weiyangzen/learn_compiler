# Research: sources/bpf-next/drivers/soundwire/amd_manager.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/amd_manager.c`
Purpose: full AMD SoundWire manager driver implementing bus ops, DAI registration, command transport, slave status handling, and system/runtime PM. Important symbols: probe/remove (`amd_sdw_manager_probe()`, `amd_sdw_manager_remove()`), transport path (`amd_sdw_xfer_msg()`, `amd_sdw_send_cmd_get_resp()`), bus callbacks (`amd_sdw_ops`, `amd_sdw_port_ops`), stream hooks (`amd_sdw_hw_params()`, `amd_set_sdw_stream()`), IRQ/work handlers, and PM callbacks in `amd_pm`. Dependencies: SoundWire core (`sdw_bus_master_add()`, `sdw_handle_slave_status()`, clock-stop helpers), ALSA SoC DAI/component APIs, ACP MMIO register tables from `amd_manager.h`, ACPI/fwnode properties, runtime PM, and platform data from `amd_init.c`.

Integration role: owns one ACP SoundWire link instance, registers it as a SoundWire master, exposes CPU DAIs to ASoC, and translates SoundWire bus operations into AMD ACP register sequences. Risks: several PM helpers return `0` even after logging failures, which can mask suspend/resume errors; `next_offset[]` in `amd_sdw_compute_params()` is static per manager index and not reset here, so repeated reconfiguration could accumulate stale offsets; many paths assume `pdev->dev.platform_data` is valid and typed correctly. Study notes: ACP revision branches drive nearly all port/register mapping logic; runtime PM supports both clock-stop and power-off modes, with extra host-wake/device-state programming for ACP70+.
