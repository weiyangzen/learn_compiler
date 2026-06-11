# Research: sources/bpf-next/drivers/block/rnull/Makefile

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnull/Makefile`
Purpose: build wiring for the Rust null block driver.

Important symbols/configuration:
- `obj-$(CONFIG_BLK_DEV_RUST_NULL) += rnull_mod.o`
- `rnull_mod-y := rnull.o`

Dependencies:
- Kconfig symbol `CONFIG_BLK_DEV_RUST_NULL`.
- Rust object compilation pipeline that emits `rnull.o`.

Integration role:
- Registers the module object name `rnull_mod`.

Risks:
- Very small file; correctness depends on Rust build integration elsewhere.

Study notes:
- The Rust source module name in `module!` matches the built object/module naming.
