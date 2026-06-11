# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_ecc.h

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_ecc.h`
- Purpose: internal API contract for Ingenic ECC engines and their NAND consumer.
- Important symbols: `struct ingenic_ecc_params` describes per-step ECC sizing; `struct ingenic_ecc_ops` defines `disable`, `calculate`, and `correct`; `struct ingenic_ecc` holds device, ops, mapped base, clock, and mutex.
- Configuration: APIs are compiled to real functions only when `CONFIG_MTD_NAND_INGENIC_ECC` is enabled; otherwise inline stubs return `-ENODEV` or no-op.
- Dependencies/integration: used both by the common NAND driver and each ECC provider; mutex in `struct ingenic_ecc` is intended to serialize hardware access across callers.
- Risks: header is explicitly internal; callers must not assume availability if Kconfig disables ECC support.
- Study notes: good entry point for understanding the abstraction boundaries before reading the provider drivers.
