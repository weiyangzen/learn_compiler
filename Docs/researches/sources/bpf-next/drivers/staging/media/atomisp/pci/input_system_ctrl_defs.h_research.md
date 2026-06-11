# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_ctrl_defs.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_ctrl_defs.h`
Large register/token definition header for the input-system controller FSM. It specifies MMIO register ids/reset values/widths plus the command and acknowledge token layouts for capture, acquisition, and overrule flows. Integration-wise this is the protocol contract between host and input-system control logic. High-risk area: token bitfield indices and port ids must exactly match firmware/hardware decoding.
