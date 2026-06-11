# Research: sources/bpf-next/drivers/clk/sophgo/clk-cv1800.h

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-cv1800.h`
Purpose: CV1800 register map and exported clock-count constants.

Important symbols/configuration: `CV1800_CLK_MAX` and `CV1810_CLK_MAX` derive from DT binding IDs; register offsets cover PLL blocks, synthesizer controls, enable/select/bypass registers, and every divider register used by `clk-cv1800.c`.

Dependencies/integration: included by the top-level driver and support code to turn macro-generated descriptors into MMIO accesses.

Risks: all later logic assumes these offsets match silicon exactly; count macros must stay aligned with DT binding enumerations.

Study notes: this is the hardware address glossary for CV18xx clock code.
