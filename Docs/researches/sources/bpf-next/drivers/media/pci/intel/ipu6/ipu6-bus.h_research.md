# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-bus.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-bus.h`
- Purpose: declares the auxiliary-device wrapper and aux-driver callback contract for IPU6 subsystems.
- Important symbols: `struct ipu6_bus_device` stores auxiliary device state plus shared MMU/firmware/package-directory pointers; `struct ipu6_auxdrv_data` defines optional fast/threaded ISR hooks and whether to wake the IRQ thread.
- Dependencies: auxiliary bus, list management, SG tables, and forward declarations for firmware, MMU, buttress, and main device types.
- Integration role: common handoff structure passed across DMA, firmware, buttress, and ISYS/PSYS code.
- Risks: several fields are ownership-sensitive (`pdata`, `fw_sgt`, `pkg_dir`); misuse can break firmware loading or DMA teardown.
- Study notes: `to_ipu6_bus_device()`, `auxdev_to_adev()`, and `ipu6_bus_get_drvdata()` are the main navigation helpers through the stack.
