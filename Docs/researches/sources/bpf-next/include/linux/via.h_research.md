# Research: sources/bpf-next/include/linux/via.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/via.h`
Purpose: small VIA chipset constants for parallel-port/SuperIO configuration. Important symbols: function-select values, mode bits, config index/data ports, IRQ/DMA routing masks. Dependencies: none. Integration role: likely consumed by low-level parport chipset support. Risks: values are raw hardware programming constants; `VIA_FUNCTION_PROBE` is explicitly magic for software only, not hardware writes. Study notes: very narrow header despite generic name.
