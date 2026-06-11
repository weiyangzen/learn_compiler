# Research: sources/bpf-next/include/dt-bindings/power/allwinner,sun20i-d1-ppu.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun20i-d1-ppu.h`
Purpose: Sun20i D1 PPU power-domain IDs. Important symbols: `PD_CPU`, `PD_VE`, `PD_DSP`. Dependencies: none. Integration: DTS power-domain specifiers use these indices against the Allwinner PPU driver. Risks/study: plain small enum; stability matters more than semantics here.
