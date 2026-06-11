# Research: sources/bpf-next/drivers/mtd/nand/raw/sm_common.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/sm_common.c`
Provides shared SmartMedia/xD registration, ID tables, OOB layouts, and bad-block marking helpers for drivers that expose those media types.

- Defines two OOB layout families: normal SmartMedia/xD 512-byte sector layout (`oob_sm_ops`) and a compatibility compromise for 256-byte small-page devices (`oob_sm_small_ops`).
- `sm_block_markbad` writes a packed `struct sm_oob` via `mtd_write_oob`, setting only `block_status = 0x0F`; this bypasses generic NAND bad-block handling.
- Supplies separate flash-ID tables for SmartMedia and xD (`nand_smartmedia_flash_ids`, `nand_xd_flash_ids`), including `NAND_BROKEN_XD` flags on larger xD parts.
- `sm_attach_chip` programs bad-block position semantics and OOB layout; `sm_register_device()` skips BBT scan, uses `nand_scan_with_ids()`, and directly registers the MTD.
- Risks: behavior is intentionally format-specific rather than generic NAND-safe, small-page handling is explicitly non-compliant with real SmartMedia layout rules, and callers must accept that the helper owns bad-block conventions.
