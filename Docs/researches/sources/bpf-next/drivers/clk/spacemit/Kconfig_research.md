# Research: sources/bpf-next/drivers/clk/spacemit/Kconfig

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/spacemit/Kconfig`
Purpose: Kconfig menu for SpacemiT CCU support.

Important symbols/configuration: umbrella `SPACEMIT_CCU` selects `AUXILIARY_BUS` and `MFD_SYSCON`; SoC-specific `SPACEMIT_K1_CCU` and `SPACEMIT_K3_CCU` select the umbrella option.

Dependencies/integration: drives the local Makefile and indicates SpacemiT clock support is organized around a shared CCU library with per-SoC frontends.

Risks: no runtime logic; just build gating.

Study notes: useful for understanding the split between common CCU code and SoC instances.
