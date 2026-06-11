# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef10_regs.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef10_regs.h`
- Purpose: register and descriptor ABI for EF10-family hardware.
- Key symbols: large set of `ER_*`, `ERF_*`, `ESF_*`, `ESE_*` constants for MMIO registers, event formats, RX/TX descriptors, interrupt/timer indirection workaround fields, and RX prefix layout constants.
- Dependencies: pure macro header; consumed by EF10/EF100 lower layers and generic queue/event code.
- Integration role: defines the bitfield contract used by descriptor population/extraction macros everywhere else.
- Risks: this is hardware ABI, so any misread of widths/bit positions breaks DMA rings, event decoding, or MMIO programming; some names overlap across revisions and rely on comments for interpretation.
- Study notes: separate mental models help: MMIO registers (`ER_*`), event fields (`ESF_*` on event entries), descriptor fields (`ESF_*`/`ERF_*`), and enumerators (`ESE_*`). The RX/TX paths in other files are much easier to follow once these groups are recognized.
