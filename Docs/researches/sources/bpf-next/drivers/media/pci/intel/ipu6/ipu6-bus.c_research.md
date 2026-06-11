# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-bus.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-bus.c`
- Purpose: wraps IPU6 internal subsystems as Linux auxiliary devices and attaches a runtime-PM power domain around them.
- Important symbols: `ipu6_bus_initialize_device()` allocates/init auxiliary devices; `ipu6_bus_add_device()` publishes them and tracks them on `isp->devices`; `ipu6_bus_del_devices()` tears all down; PM domain hooks call `ipu6_buttress_power()` around `pm_generic_runtime_suspend/resume`.
- Dependencies: auxiliary bus, runtime PM, PCI-parented `struct ipu6_device`, and buttress power-control callbacks.
- Integration role: decouples sub-drivers like ISYS/PSYS from the monolithic PCI device while still sharing ISP state, MMU, firmware, and power sequencing.
- Risks: suspend path resumes the child if buttress power-down fails, returning `-EBUSY`/`-EIO`; lifetime depends on the `auxiliary_device` release callback freeing both `pdata` and wrapper.
- Study notes: this is the glue between PCI core code and per-function drivers; read together with `ipu6-bus.h`.
