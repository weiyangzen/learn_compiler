# Research: sources/bpf-next/drivers/mtd/nand/raw/plat_nand.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/plat_nand.c`
- Purpose: generic platform NAND wrapper that turns board-provided callbacks and partition info into a standard raw NAND device.
- Important symbols: `struct plat_nand_data` stores controller/chip/MMIO base and optional READY GPIO; `plat_nand_probe()` wires `platform_nand_data.ctrl.*` hooks into `chip->legacy.*`; `plat_nand_attach_chip()` supplies default soft-Hamming ECC selection.
- Dependencies/integration: requires `struct platform_nand_data` from platform data even for OF-matched `"gen_nand"` devices, optionally overrides `dev_ready` with a `"ready"` GPIO, and uses `mtd_device_parse_register()` with platform-provided partition probe types.
- Risks/study notes: this is almost entirely policy-free glue, so correctness depends on external callback implementations; OF matching does not replace the need for platform data; bad/missing callback combinations can only fail late during scan/use.
