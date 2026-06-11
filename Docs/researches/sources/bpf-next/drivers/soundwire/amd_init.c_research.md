# Research: sources/bpf-next/drivers/soundwire/amd_init.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/amd_init.c`
Purpose: AMD SoundWire init library that enables ACP SoundWire pads, instantiates per-link `amd_sdw_manager` platform devices, starts them, and exposes helper APIs to collect discovered slaves. Important symbols: `sdw_amd_probe()`, `sdw_amd_exit()`, `sdw_amd_get_slave_info()`, internal `sdw_amd_probe_controller()`, `sdw_amd_startup()`, and pad programming via `amd_enable_sdw_pads()`. Dependencies: ACPI handle lookup, ACP MMIO resources from `sdw_amd_res`, `platform_device_register_full()`, exported `amd_sdw_manager_start()`, and SoundWire bus slave lists.

Integration role: this is a library-style front end, not the manager driver itself; it creates child platform devices named `amd_sdw_manager` and passes `acp_sdw_pdata` plus shared MMIO resource/state. Risks: `sdw_res->end = res->addr + res->reg_range` may depend on inclusive-vs-exclusive resource semantics; startup failure after child creation does not unwind child registration here; `sdw_amd_get_slave_info()` stores raw `sdw_slave *` pointers in a flex array, so lifetime depends on manager/slave stability. Study notes: memory is intentionally manual, not `devm_*`, because this helper may run from workqueues outside a parent probe lifecycle.
