# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_onfi.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_onfi.c`
- Purpose/integration: ONFI discovery/parser path. It validates/reconstructs parameter pages, populates geometry and ECC requirements, records ONFI timing/feature metadata, and exposes `chip->parameters.onfi`.
- Important symbols/deps: `onfi_crc16()`, `nand_flash_detect_ext_param_page()`, `nand_bit_wise_majority()`, `nand_onfi_detect()`. Depends on low-level read-id/param-page/read-column ops, manufacturer `fixup_onfi_param_page()` hooks, `nanddev_set_ecc_requirements()`, and `nand_legacy_adjust_cmdfunc()` for legacy column-change compatibility.
- Risks/study notes: when ONFI geometry fields are not powers of two, the code truncates them to the nearest lower power of two for MTD compatibility. If all three parameter pages fail CRC it attempts bit-wise majority recovery; extended parameter parsing only runs for ONFI 2.1+ with the advertised feature bit.
