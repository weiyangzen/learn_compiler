# Research: sources/bpf-next/drivers/input/rmi4/rmi_driver.h

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_driver.h`
- Purpose: declarations and constants for the physical RMI driver core and shared helper interfaces.
- Important symbols/config: PDT constants, register-descriptor structs, function prototypes for reset/IRQ/PDT/init flows, optional F03/F34 helper stubs, and extern declarations for all function handlers.
- Dependencies/integration/risk: shared across the entire RMI stack; study focus should be how optional stubs preserve call sites when features are disabled and how PDT/register-descriptor constants shape low-level parsing in `rmi_driver.c`.
