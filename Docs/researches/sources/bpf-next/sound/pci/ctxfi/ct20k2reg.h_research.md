# Research: sources/bpf-next/sound/pci/ctxfi/ct20k2reg.h

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ct20k2reg.h`
Purpose: condensed register map for the 20k2 X-Fi family. Important symbols: timer/GPIO/PLL registers, SRC control blocks, virtual-memory registers, transport control, audio I/O/SPDIF registers, and mixer address bases. Integration role: low-level ABI for the 20k2 hardware backend and any code that needs register constants without duplicating them. Study notes: compared with `ct20k1reg.h`, this file is narrower and organized around functional blocks rather than the full raw map.
