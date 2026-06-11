# Research: sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-bus.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-bus.c`
- Purpose: core Freescale/NXP Management Complex bus implementation. It registers `fsl_mc_bus_type`, instantiates MC objects as Linux devices, manages the root DPRC container, DMA/IOMMU setup, sysfs bus controls, and root platform-driver probe/remove.
- Important symbols: `struct fsl_mc`, `struct fsl_mc_addr_translation_range`, `fsl_mc_bus_match()`, `fsl_mc_dma_configure()`, `fsl_mc_device_add()/remove()`, `fsl_mc_get_endpoint()`, `fsl_mc_bus_probe()`, exported `fsl_mc_bus_type` and per-object `device_type`s.
- Dependencies/integration: depends heavily on MC command helpers from `fsl-mc-private.h` (`dprc_*`, `mc_send_command`, `fsl_create_mc_io`), Linux device model, OF/ACPI DMA config, MSI/IOMMU infrastructure, and platform resources for the root MC portal/registers.
- Risks/study notes: object type support is string-table driven in `fsl_mc_get_device_type()`, so unknown firmware object types fail hard. MMIO region translation has several firmware-compatibility workarounds, especially for missing `base_address` and child DPRC portal base calculation. Bus-wide `autorescan_show()` writes into one buffer across `bus_for_each_dev()`, so semantics depend on root-DPRC enumeration rather than explicit aggregation.
