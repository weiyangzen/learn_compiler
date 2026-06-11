# Research: sources/bpf-next/drivers/clk/socfpga/stratix10-clk.h

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/socfpga/stratix10-clk.h`
Purpose: descriptor schema and constructor prototypes for Stratix 10, N5X, and Agilex-family clock drivers.

Important symbols/configuration: `struct stratix10_clock_data` wraps MMIO base plus `clk_hw_onecell_data`; descriptor structs encode IDs, names, parent lists, register offsets, mux/divider/bypass metadata; prototypes expose family-specific registration helpers like `s10_register_gate()` and `agilex5_register_pll()`.

Dependencies/integration: consumed by `clk-s10.c` and presumably peer SoC drivers; relies on CCF core types (`clk_hw`, `clk_parent_data`).

Risks: ABI between table files and helper implementations is entirely positional; field misuse causes subtle runtime clock errors.

Study notes: understanding these structs is prerequisite for reading any Stratix/Agilex table-driven clock file.
