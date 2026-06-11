# Research: sources/bpf-next/include/linux/mfd/ti-lmu.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/ti-lmu.h`
Public TI LMU core header with device IDs, max-current enum, regulator IDs for bias/boost outputs, notifier event ID, and shared `struct ti_lmu`. It connects MFD core, GPIO enable handling, and child notification for monitor completion. Risk is small; consumers mainly need the right chip ID and output ID mapping.
