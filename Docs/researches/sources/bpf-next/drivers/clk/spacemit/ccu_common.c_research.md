# Research: sources/bpf-next/drivers/clk/spacemit/ccu_common.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu_common.c`
Purpose: shared probe/registration logic for SpacemiT CCU drivers. It registers clocks with the common clock framework and optionally spawns an auxiliary reset-controller device.

Important symbols/configuration: `spacemit_ccu_register()` allocates `clk_hw_onecell_data`, injects `regmap`/`lock_regmap` into each `ccu_common`, registers all non-NULL `clk_hw`s, and publishes an OF clock provider; `spacemit_ccu_reset_register()` builds an `auxiliary_device` named from `spacemit_ccu_data.reset_name`; `spacemit_ccu_probe()` resolves the main syscon regmap and, for PLL nodes, an extra `spacemit,mpmu` phandle used for lock polling.

Dependencies: Linux devres, OF clock provider, `regmap`, `syscon`, auxiliary bus, and the local `ccu_common.h` abstractions.

Integration role: central glue that decouples SoC files from registration mechanics. Both K1 and K3 probe paths are one-line wrappers into this file.

Risks/study notes: PLL registration assumes the `compat` argument identifies nodes needing a secondary lock regmap; NULL entries in `hws` become `ERR_PTR(-ENOENT)` intentionally; reset support is separated via auxiliary devices rather than embedded reset-controller registration.
