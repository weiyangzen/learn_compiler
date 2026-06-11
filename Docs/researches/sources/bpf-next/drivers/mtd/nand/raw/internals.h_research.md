# Research: sources/bpf-next/drivers/mtd/nand/raw/internals.h

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/internals.h`
- Purpose: private raw NAND core header for core/manufacturer helpers, not intended for controller drivers.
- Important symbols: manufacturer ID constants, `struct nand_manufacturer_ops`, `struct nand_manufacturer_desc`, and many internal core helper prototypes. Inline helpers `nand_has_exec_op()`, `nand_check_op()`, `nand_exec_op()`, and `nand_controller_can_setup_interface()` encapsulate controller-op checks.
- Dependencies/integration: includes public `linux/mtd/rawnand.h` and exposes internal symbols used across raw NAND core compilation units.
- Risks: header explicitly warns controller drivers not to include it; any out-of-tree code depending on these internals would be brittle against core refactors.
- Study notes: the inline `nand_exec_op()` path shows the core contract around `op->cs` validation and `check_only` probing.
