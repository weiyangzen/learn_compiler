# Research: sources/bpf-next/include/linux/mcb.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mcb.h`
Defines the MEN Chameleon Bus core object model: `struct mcb_bus`, `mcb_device`, `mcb_driver`, conversion helpers, and registration/allocation/resource APIs. Key symbols include `CHAMELEON_FILENAME_LEN`, embedded `struct device` usage, bus/device IDs from `mod_devicetable`, and driver-registration macros like `module_mcb_driver`.
Dependencies are standard driver-core and IRQ/resource types. Integration role is a full subsystem header for FPGA-described devices on Chameleon carriers; risks are mainly lifetime/ownership issues around allocated bus/device objects and keeping BAR/IRQ resource bookkeeping consistent.
