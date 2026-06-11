# Research: sources/bpf-next/drivers/mtd/chips/cfi_probe.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/cfi_probe.c`
- Purpose: generic CFI probe implementation that enters query mode, reads the CFI table, discovers manufacturer/device IDs, and detects aliased chips across a mapped NOR window.
- Important symbols: `cfi_probe_chip()` performs per-base probing and alias checks; `cfi_chip_setup()` allocates/populates `struct cfi_ident`; `cfi_early_fixup()` applies pre-MTD geometry corrections; `fixup_s70gl02gs_chips()` rewrites bad CFI geometry for a specific AMD/Spansion part.
- Dependencies: `linux/mtd/xip.h` for XIP-safe query-mode entry/exit, `cfi_qry_mode_on/off`, `cfi_send_gen_cmd`, `cfi_read_query*`, and `mtd_do_chip_probe()` from `gen_probe.c`.
- Integration role: registered as chip driver `"cfi_probe"`; it is the front door for CFI-compliant maps and hands the populated `cfi_private` to command-set-specific drivers later.
- Risks and study notes: alias detection is heuristic and explicitly admits false positives if flash data happens to resemble `QRY`; the early-fixup table can change chip geometry before multi-chip detection, so it materially affects `chipshift` and `numchips`; the XIP wrappers are important if execution-in-place is enabled.
