# Research: sources/bpf-next/drivers/mtd/chips/gen_probe.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/gen_probe.c`
- Purpose: generic chip-identification framework shared by CFI- and JEDEC-style probes, including interleave/device-width search, multi-chip discovery, and command-set dispatch.
- Important symbols: `mtd_do_chip_probe()`, `genprobe_ident_chips()`, `genprobe_new_chip()`, `check_cmd_set()`, and `cfi_cmdset_unknown()`.
- Dependencies: `chip_probe` callbacks, flexible allocation of `struct cfi_private` with per-chip `flchip` array, bitmap tracking of valid chip positions, and exported command-set entry points `cfi_cmdset_0001/0002/0020`.
- Integration role: this is the bridge between low-level chip-identification logic and command-set-specific MTD backends; both `cfi_probe.c` and `jedec_probe.c` call into it.
- Risks and study notes: `chipshift` is derived from `DevSize` and then widened by interleave, so it directly controls alias scanning and chip count; unsupported command sets fall back to dynamic symbol lookup/module loading, so feature availability depends on build config and module presence.
