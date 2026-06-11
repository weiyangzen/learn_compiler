# Research: sources/bpf-next/drivers/pcmcia/yenta_socket.h

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/yenta_socket.h`
Shared definitions for the Yenta driver: CB register offsets/bitfields, power flags, `struct cardbus_type`, and `struct yenta_socket`. Important fields in `yenta_socket` are the PCI device pointer, IRQs, mapped base, `pcmcia_socket`, quirk-type hooks, probe state, scratch `private[]`, and saved PCI state. Study note: the quirk headers compile against this structure and access `private[]` slots by convention, so those indices are part of an implicit internal ABI.
