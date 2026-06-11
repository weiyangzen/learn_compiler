# Research: sources/bpf-next/include/linux/clkdev.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/clkdev.h`
- Purpose: clock lookup/alias infrastructure for mapping `(dev_id, con_id)` pairs to `struct clk` or `struct clk_hw`.
- Important symbols/configuration: `struct clk_lookup` stores lookup entries; `CLKDEV_INIT` is a static initializer; `clkdev_add/drop/create`, `clk_register_clkdev()`, and alias helpers build the lookup table.
- Dependencies: includes slab for dynamic entry allocation and depends on both consumer (`struct clk`) and provider (`struct clk_hw`) types.
- Integration role: legacy and platform code can register named clock mappings independently of DT phandles, enabling `clk_get()` resolution by device name/connection ID.
- Risks: lookup namespace is string-based and global, so collisions or stale aliases are plausible. Both `clk` and `clk_hw` fields exist in one struct, so users must populate the right side consistently.
- Study notes: this is the non-DT discovery layer for the clock framework.
