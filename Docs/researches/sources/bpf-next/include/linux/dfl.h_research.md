# Research: sources/bpf-next/include/linux/dfl.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dfl.h`
Purpose: bus/device API for DFL (Device Feature List) FPGA devices and drivers. It defines both the device object model and driver registration surface.

Important symbols: `enum dfl_id_type`, `struct dfl_device`, `struct dfl_driver`, `to_dfl_dev()`, `dfl_driver_register()`, `module_dfl_driver()`, and `dfh_find_param()`. Dependencies are the generic driver model and module device tables.

Integration role: feature drivers bind against DFL subdevices using `id_table` matching and `probe/remove` callbacks. Risk areas are ABI-like structure fields such as `mmio_res`, `irqs`, `dfh_version`, and opaque parameter blobs (`param_size`/`params`), which require strict producer/consumer agreement.

Study notes: this file is interface-only; actual bus semantics and `struct dfl_fpga_cdev` ownership are not visible here.
