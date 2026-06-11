# Research: sources/bpf-next/sound/pci/lx6464es/lx_core.h

Source group: `group-004251-1e03ed05a561`
Grouped report: `Docs/researches/groups/group-004251-1e03ed05a561_research.md`

## `sources/bpf-next/sound/pci/lx6464es/lx_core.h`
- Purpose: public internal API for the LX6464ES low-level core.
- Key symbols/config: register enums (`eReg_*`, `ePLX_*`), `struct lx_rmh`, prototypes for DSP/pipe/stream/buffer/level/IRQ helpers, stream-format helper constants, and `unpack_pointer()` for 64-bit DMA addresses.
- Dependencies/integration: included by `lx6464es.h` and `lx_core.c`; it is the contract between the ALSA-facing layer and the low-level messaging/IRQ layer.
- Risks/study notes: this header mixes hardware register definitions, protocol helpers, and semantic stream-state constants. It also duplicates `START_STATE` / `PAUSE_STATE`, which is harmless but a maintenance smell.
