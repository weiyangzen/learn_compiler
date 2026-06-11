# Research: sources/bpf-next/drivers/clk/microchip/clk-core.h

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/microchip/clk-core.h`
- Purpose/integration: Declares common PIC32 clock data structures (`pic32_clk_common`, descriptor structs for sys PLL/sysclk/ref osc/peripheral/sec osc) plus exported ops/register helpers.
- Important details/risks: This header is the contract between SoC-specific registration code and the generic implementation in `clk-core.c`; descriptor fields are raw register offsets and must match the target SoC layout exactly. It also exposes which clock types support custom ops versus generic parent/divider composition.
