# Research: sources/bpf-next/arch/mips/lantiq/clk.h

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/clk.h`
Purpose: local clock definitions and SoC-specific frequency helper declarations.

Important symbols/configuration: many fixed frequency macros (`CLOCK_*`), custom `struct clk` with `clk_lookup`, rate table, module/bits metadata, and platform callbacks (`enable`, `activate`, `reboot`, etc.); declarations for `clkdev_add_static()` and xway-family rate calculators.

Dependencies/integration: shared by Lantiq common, Falcon, and XWAY code; provides the API used by drivers registering synthetic clock domains.

Risks: custom `struct clk` diverges from common clock framework expectations; users must understand which callbacks are meaningful.

Study notes: this header explains why the platform uses `clkdev_add` plus custom per-clock callbacks rather than CCF.
