# Research: sources/bpf-next/sound/soc/sof/amd/acp-dsp-offset.h

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp-dsp-offset.h`
- Purpose: register/offset constant map for ACP DMA, DSP, ATU, interrupt, SHA, scratch, cache, and SoundWire wake/error blocks across ACP generations.
- Important content: separate ACP vs ACP70 DMA layouts, PGFSM/clkmux bases, interrupt status/control offsets, scratch base, cache registers, SoundWire wake/PME bits.
- Integration role: low-level ABI between C code and ACP MMIO layout; widely consumed by loader, IPC, stream, PM, IRQ, and PCI descriptor files.
- Risks/study notes: many macros alias newer generations to older offsets; correctness is entirely register-map dependent, with no type safety.
