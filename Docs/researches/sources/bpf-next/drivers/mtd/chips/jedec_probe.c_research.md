# Research: sources/bpf-next/drivers/mtd/chips/jedec_probe.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/jedec_probe.c`
- Purpose: JEDEC/autoselect probe path for non-CFI flash, with a large static device table used to synthesize a CFI-like geometry description.
- Important symbols: `enum uaddr` and `unlock_addrs[]` encode unlock-address families; `struct amd_flash_info jedec_table[]` is the core part database; `jedec_match()`, `cfi_jedec_setup()`, and `jedec_probe_chip()` implement detection.
- Dependencies: CFI utility helpers for command/address building, `mtd_do_chip_probe()` from `gen_probe.c`, and page/bus geometry from `cfi_private`.
- Integration role: registered as `"jedec_probe"`; when a part is not CFI-capable, this path can still create `cfi_private`/`cfiq` state and then reuse the same command-set dispatch machinery as true CFI parts.
- Risks and study notes: detection is heuristic and table-driven, with many vendor quirks and several `FIXME` comments; unlock-address correctness is critical because the probe cycles through multiple candidates; alias checks mirror CFI logic but can still be fooled by data patterns that look like autoselect IDs.
