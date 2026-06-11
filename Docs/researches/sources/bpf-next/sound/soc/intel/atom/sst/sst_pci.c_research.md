# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst_pci.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_pci.c`
- Purpose: PCI enumeration frontend for SST devices.
- Important symbols: `sst_platform_get_resources()`, `intel_sst_probe()`, `intel_sst_remove()`, PCI ID table `intel_sst_ids`, and driver `sst_driver`.
- Dependencies: Uses `pci->dev.platform_data` for platform info, `sst_alloc_drv_context()`, `sst_context_init()`, `sst_configure_runtime_pm()`, and `relocate_imr_addr_mrfld()` for DDR base validation.
- Integration role: PCI counterpart to `sst_acpi.c`; it maps PCI BARs for DDR/SHIM/SRAM/IRAM/DRAM, initializes the SST core, and registers PM support.
- Risks: Probe ordering is slightly odd: `sst_context_init()` is called before `pcim_enable_device()` and BAR mapping in visible code, so `context_init` must not depend on mapped resources yet. Only Tangier (`PCI_DEVICE_ID_INTEL_SST_TNG`) is matched here.
- Study notes: Compared with ACPI, PCI path is simpler and depends on platform data supplied externally. Resource validation against firmware library base is a notable hardware sanity check.
