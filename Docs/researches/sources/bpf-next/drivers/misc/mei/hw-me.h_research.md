# Research: sources/bpf-next/drivers/misc/mei/hw-me.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hw-me.h`
Purpose: declarations for the ME transport backend and per-platform configuration model.

Important symbols/configuration:
- `struct mei_cfg` packages FW status layout, quirk probe, kind string, DMA sizes, and capability bits.
- `struct mei_me_hw` stores MMIO base, IRQ, PG state, D0i3 support, FW status reader, and polling-thread state.
- `enum mei_cfg_idx` enumerates configuration table indices that must match `mei_cfg_list[]`.

Dependencies:
- Pulls in `mei_dev.h`, `client.h`, and kernel PCI/IRQ headers.
- Works with `hw-me.c` as the implementation.

Integration role:
- Defines the hardware-private tail structure hung off `struct mei_device->hw`.

Risks:
- The enum/table synchronization note is real: mismatches would select the wrong transport configuration.

Study notes:
- `to_me_hw(dev)` explains the common pattern used throughout the backend: `struct mei_device` is allocated with trailing hardware-private storage.
