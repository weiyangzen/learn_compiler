# Research: sources/bpf-next/drivers/fpga/dfl.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/dfl.c`
- Purpose: Core DFL framework. It defines the DFL bus, enumerates FIUs/private features from DFH lists, creates platform devices and `dfl_device` children, manages char-device numbering, port ops, interrupts, and SR-IOV-related port release/assign flows.
- Important symbols: DFL bus callbacks (`dfl_bus_match/probe/remove/uevent`), feature enumeration pipeline (`parse_feature_list()`, `create_feature_instance()`, `build_info_commit_dev()`), container APIs `dfl_fpga_feature_devs_enumerate()` / `dfl_fpga_feature_devs_remove()`, IRQ/eventfd binding `dfl_fpga_set_irq_triggers()`.
- Dependencies: Internal DFL definitions from `dfl.h`, FPGA region framework (`fpga_region_register()`), Linux bus/device core, IDA/IDR, eventfd, and platform devices.
- Integration role: Central orchestration layer between transport drivers like `dfl-pci.c`, per-feature platform drivers, and the exported DFL bus used by private-feature subdrivers such as `dfl-n3000-nios.c`.
- Risks: Enumeration logic mixes DFHv0 and DFHv1 semantics, relative/absolute CSR addressing, private-feature size workarounds, and per-feature IRQ extraction. A malformed DFH chain can fail late after partial device creation, though cleanup paths are present.
- Study notes: The file has two parallel abstractions: platform devices per FIU (`dfl-fme`, `dfl-port`) and bus devices per private subfeature (`struct dfl_device`). Also note the global port-ops registry, which exists specifically so hidden/released ports remain operable for FME workflows.
