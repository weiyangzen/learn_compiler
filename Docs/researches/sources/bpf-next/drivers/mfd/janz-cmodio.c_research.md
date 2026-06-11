# Research: sources/bpf-next/drivers/mfd/janz-cmodio.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/janz-cmodio.c`
Purpose: PCI carrier-board MFD driver for Janz CMOD-IO, instantiating user-specified MODULbus modules as child devices.  
Important symbols/configuration: module parameters `modules[]`/`num_modules`, `cmodio_setup_subdevice()` building three resources per child (MODULbus BAR, control BAR, shared IRQ), and sysfs `modulbus_number` exposing carrier hex-switch position.  
Dependencies/integration: uses PLX-based PCI IDs, `struct janz_cmodio_onboard_regs`, `janz_platform_data`, and MFD core; actual child names come directly from module parameters.  
Risks/study notes: device model is operator-configured rather than autodetected, so wrong module strings or counts will mis-enumerate hardware.
