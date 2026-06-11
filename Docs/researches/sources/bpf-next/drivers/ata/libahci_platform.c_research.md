# Research: sources/bpf-next/drivers/ata/libahci_platform.c

Source group: `group-001042-925168f34861`
Grouped report: `Docs/researches/groups/group-001042-925168f34861_research.md`

## `sources/bpf-next/drivers/ata/libahci_platform.c`
Purpose: platform-device support library for AHCI controllers that are not discovered/configured as PCI devices. It handles clocks, resets, PHYs, regulators, DT/firmware-derived HBA configuration, host bring-up, shutdown, and suspend/resume.

Important symbols/configuration: exported `ahci_platform_ops` inherits `ahci_ops` and adds `host_stop`; resource helpers `ahci_platform_enable_*` / `disable_*`; firmware parsing via `ahci_platform_get_firmware()` for `hba-cap`, `ports-implemented`, and per-port `hba-port-cap`; allocation/probe entrypoints `ahci_platform_get_resources()` and `ahci_platform_init_host()`; shutdown and PM helpers `ahci_platform_shutdown()`, `ahci_platform_suspend_host()`, `ahci_platform_resume_host()`, `ahci_platform_suspend()`, `ahci_platform_resume()`.

Dependencies: device tree / OF child iteration, platform resources/IRQs, generic PHY framework, regulator and reset frameworks, runtime PM, libata/AHCI shared code from `libahci.c`.

Integration role: `ahci_platform_get_resources()` constructs `ahci_host_priv`, maps MMIO, gathers clocks/regulators/resets/PHYs, enumerates per-port child nodes, derives `mask_port_map`, and enables runtime PM. `ahci_platform_init_host()` then feeds that state into common AHCI init: save config, set ATA flags based on capabilities, allocate host ports, mark disabled ports as dummy, enable 64-bit DMA if possible, reset/init/print controller, and activate it. Shutdown and PM wrappers combine libata host suspend/resume with platform resource sequencing.

Risks: resource management is order-sensitive and rollback-heavy; regulator ownership is partly manual (`target_pwrs` are not fully devm-managed); DT mistakes in child `reg` indices or port counts can silently mask ports or cause `-EINVAL`; `pm_runtime_get_sync()` result is not checked before marking `got_runtime_pm`; suspend/resume correctness depends on matching external drivers calling resource enable/disable in the documented order.

Study notes: this file is the bridge between firmware-described SoC wiring and the generic AHCI engine. The most instructive parts are the resource sequencing and how DT properties override HBA capability/port-cap registers before common AHCI init runs.
