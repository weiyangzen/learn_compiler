# Research: sources/bpf-next/drivers/bus/mhi/host/pci_generic.c

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/pci_generic.c`
- Purpose: generic PCI transport/controller driver that instantiates the MHI host core for many modem SKUs, providing PCI MMIO accessors, runtime PM integration, IRQ vector setup, crash recovery, reset handling, and per-device channel/event topology tables.
- Important symbols/configuration: `struct mhi_pci_dev_info` captures per-device firmware paths, EDL support, BAR choice, DMA width, wake model, and controller configs. The many `MHI_CHANNEL_CONFIG_*` / `MHI_EVENT_CONFIG_*` macros expand into static modem-specific `mhi_controller_config` tables. `mhi_pci_probe()` wires the transport callbacks, claims PCI resources, saves PCI config state, registers the controller, prepares contexts, and starts async power-up.
- Dependencies: depends on the generic MHI host API (`mhi_register_controller`, `mhi_prepare_for_power_up`, `mhi_async_power_up`, `mhi_pm_suspend/resume`, `mhi_power_down`, etc.), PCI core, runtime PM, MSI/MSI-X allocation, timers/workqueues, and modem firmware naming conventions.
- Integration role: this is the primary concrete backend feeding `init.c`/`main.c`/`pm.c`. It maps PCI devices to MHI configurations and translates bus-level failures or low-power transitions into generic MHI operations.
- Risks: `mhi_pci_get_irqs()` mutates `event_cfg[i].irq` when vectors are shared, so configs must be writable and not assumed immutable elsewhere. Recovery paths are numerous (`health_check`, AER callbacks, reset callbacks, runtime resume fallback) and rely on `mhi_pdev->status` bits staying coherent. Different device families vary in firmware/EDL/reset semantics, so config mistakes can misroute channels or break power-up.
- Study notes: the file is split conceptually into static topology data and the actual transport driver. The runtime suspend/resume and recovery work functions are the best entry points for understanding how generic MHI PM states map onto PCI D-states and surprise-removal/error recovery.
