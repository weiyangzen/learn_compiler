# Research: sources/bpf-next/include/dt-bindings/power/allwinner,sun55i-a523-ppu.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun55i-a523-ppu.h`
Purpose: Sun55i A523 PPU domain IDs. Important symbols: `PD_DSP`, `PD_NPU`, `PD_AUDIO`, `PD_SRAM`, `PD_RISCV`. Dependencies: none. Integration: DTS uses these for the A523 PPU node, separate from PCK-600 domains. Risks/study: same `PD_*` naming pattern across Allwinner headers can be misleading; binding scope is per-controller file.
