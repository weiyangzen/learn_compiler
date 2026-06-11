# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/pci.c

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/pci.c`
- Purpose: full PCI/AHB HIF implementation for ath10k, including device discovery, CE ring topology, MMIO access, power-save wake/sleep handling, IRQ/NAPI, BMI/diag transport, reset flows, crash dump capture, and module registration.
- Important configuration: module params `irq_mode` and `reset_mode`; PCI ID tables and supported chip/revision table; static CE host config, target CE config, and service-to-CE map arrays define the host/firmware transport ABI.
- Core transport pieces: `ath10k_bus_pci_read32/write32()` wrap MMIO with bounds checks and wake/sleep transitions; CE RX/TX callbacks feed HTC/HTT handlers; diag read/write paths use CE7 as a polling “diagnostic window” with DMA-coherent bounce buffers.
- Power-management logic: `ps_lock`, `ps_awake`, `ps_wake_refcount`, and `ps_timer` implement delayed PCI sleep; `ath10k_pci_force_wake()` bypasses normal refcounted PS when needed; `ath10k_pci_sleep_sync()` forces a clean suspended state.
- Reset/recovery: chip-specific reset functions split QCA988x/QCA6174/QCA99x0 behavior; warm reset has explicit comments about host hangs and unreliable CE recovery; crash handling queues `dump_work`, captures registers and memory, then calls `ath10k_core_start_recovery()`.
- Firmware/bootstrap integration: `ath10k_pci_init_config()` writes target-side `pcie_state`, CE config, service map, PCIe config flags, and host-interest options; `ath10k_pci_hif_ops` and `ath10k_pci_bus_ops` are the main interfaces consumed by ath10k core/CE layers.
- Driver lifecycle: `ath10k_pci_probe()` selects per-chip reset/address-translation hooks, allocates core state, claims PCI BAR, initializes IRQ/NAPI/resources, validates chip ID, resets the device, then registers with ath10k core. `remove`, PM suspend/resume, and module init/exit complete the bus driver.
- Dependencies: Linux PCI, DMA, NAPI, timers, workqueues, irq APIs; ath10k core/debug/coredump/BMI/HIF/HTC/CE layers; firmware register definitions from included headers.
- Risks: this file is highly stateful and hardware-specific. Visible hazard points include incomplete MSI mask support on some chips, multiple `FIXME`/`HACK` comments, delicate posted-write flush requirements, retry loops with busy waits, and CE/ring cleanup that depends on strict ownership ordering during stop/reset paths.
- Study notes: the most important mental model is the layered split between bus ops, HIF ops, CE rings, and firmware host-interest initialization. The CE config tables near the top explain much of the rest of the file.
