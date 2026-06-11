# Research: sources/bpf-next/drivers/usb/c67x00/Makefile

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/c67x00/Makefile`
- Purpose: build definition for the Cypress C67X00 USB controller support.
- Important symbols/config: single module `c67x00.o` composed from `c67x00-drv.o`, `c67x00-ll-hpi.o`, `c67x00-hcd.o`, `c67x00-sched.o`.
- Dependencies/integration: built under `CONFIG_USB_C67X00_HCD`; shows the split between platform/common driver, HPI low-level transport, HCD logic, and scheduler.
- Risks/study notes: `c67x00-sched.o` is referenced but not visible in this prompt, so queueing/bandwidth details in the HCD are only partially visible here.
