# Research: sources/bpf-next/drivers/sh/Makefile

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/Makefile`
- Purpose: build orchestration for SH-specific drivers.
- Key symbols/config: always builds `pm_runtime.o`; conditionally includes `intc/`, `clk/` when `!CONFIG_COMMON_CLK && CONFIG_HAVE_CLK`, and `maple/`.
- Dependencies/integration: shows that this subtree contains both legacy SH clock code and Dreamcast Maple support.
- Risks: the `ifneq ($(CONFIG_COMMON_CLK),y)` guard means these legacy SH clocks are mutually exclusive with common clock framework builds.
- Study notes: this is the quickest way to see which SH subsystems are legacy-only.
