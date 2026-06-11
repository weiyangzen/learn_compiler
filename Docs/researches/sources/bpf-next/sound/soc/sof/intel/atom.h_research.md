# Research: sources/bpf-next/sound/soc/sof/intel/atom.h

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/atom.h`
- Purpose: Atom-family hardware layout header defining DSP memory/peripheral offsets, BAR indices, panic extraction, and shared function prototypes.
- Important symbols: memory map constants (`IRAM_OFFSET`, `DRAM_OFFSET`, `MBOX_OFFSET`, `EXCEPT_OFFSET`), SSP/DMAC offsets, `PANIC_OFFSET(x)`, BAR IDs (`DSP_BAR`, `PCI_BAR`, `IMR_BAR`), and declarations for the exported Atom helpers and `atom_dai`.
- Dependencies: consumed by Atom-family C files such as `atom.c` and `byt.c`; assumes generic kernel helpers/macros like `GENMASK_ULL` and SOF device types are available through including translation units.
- Integration role: centralizes ABI-relevant register offsets and mailbox layout so multiple platform drivers share one definition of the Atom DSP address space.
- Risks/study notes: constants are hardware contract, so mismatches are high-impact; `atom_get_window_offset()` currently always returns `MBOX_OFFSET`, signaling a very simple window model compared with HDA-era windowed SRAM.
