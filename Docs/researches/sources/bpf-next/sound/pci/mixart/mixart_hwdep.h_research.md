# Research: sources/bpf-next/sound/pci/mixart/mixart_hwdep.h

Source group: `group-004252-5e210d130ed3`
Grouped report: `Docs/researches/groups/group-004252-5e210d130ed3_research.md`

## `sources/bpf-next/sound/pci/mixart/mixart_hwdep.h`
- Purpose: low-level hardware access and board-register definition header for miXart.
- Important symbols/configuration: endian-aware `readl_be/writel_be/readl_le/writel_le`; BAR access macros `MIXART_MEM()` and `MIXART_REG()`; daughterboard type constants; BAR sizes; pseudo-register offsets; mailbox FIFO offsets; interrupt register offsets/masks.
- Dependencies: `sound/hwdep.h` and architecture raw I/O primitives.
- Integration role: supplies the physical register map consumed by mailbox core and firmware loader code; without this header the rest of the driver has no MMIO vocabulary.
- ABI/hardware relevance: mailbox stacks, frame sizes, pseudo-register status locations, and reset/interrupt registers are all defined here, so this file is central to any board-level reverse engineering.
- Risks: all offsets are hard-coded; mistakes here would silently corrupt mailbox traffic or firmware staging; the helper macros assume BARs were mapped and sized correctly earlier in probe.
- Study notes: pair this with `mixart_core.c` to understand mailbox ring movement and with `mixart_hwdep.c` to understand firmware status polling.
