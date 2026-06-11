# Research: sources/bpf-next/drivers/fpga/dfl.h

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/dfl.h`
- Purpose: Shared internal header for DFL framework and DFL-based drivers. It defines DFH register layouts, feature IDs, core structs, helper macros, and exported DFL APIs.
- Important symbols: DFH/DFHv1 field macros, FIU and private feature IDs, `struct dfl_feature`, `struct dfl_feature_dev_data`, `struct dfl_fpga_cdev`, `struct dfl_fpga_port_ops`, feature iteration macro `dfl_fpga_dev_for_each_feature()`.
- Dependencies: Linux FPGA region framework, eventfd, platform devices, IRQ/polling helpers, and public `linux/dfl.h`.
- Integration role: Shared contract between the DFL core, PCI transport, per-feature platform drivers, and DFL bus drivers. It encodes the ABI of internal feature enumeration.
- Risks: Many helpers assume valid initialized objects and use `WARN_ON()` rather than defensive recovery. DFH constants and resource semantics are hardware-facing, so mistakes here affect every DFL consumer.
- Study notes: `FEATURE_ID_FIU_HEADER` and `FEATURE_ID_AFU` are synthetic IDs used by the framework, not raw private-feature IDs. The header is the quickest map of DFL object model boundaries.
