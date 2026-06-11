# Research: sources/bpf-next/drivers/mtd/nand/raw/pasemi_nand.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/pasemi_nand.c`
- Purpose: raw NAND driver for the PA Semi on-chip/localbus NAND interface, bridging OF-described flash mapping with a PCI-exposed LPC control register.
- Important symbols: `struct pasemi_ddata` carries `nand_chip`, cached LPC control address, and controller; `pasemi_hwcontrol()` drives CLE/ALE by MMIO offset and flushes posted writes with `eieio()`/`inl()`; `pasemi_device_ready()` reads ready from `LBICTRL_LPCCTL_NR`.
- Dependencies/integration: requires OF resource 0 for data window plus a PCI device `PCI_VENDOR_ID_PASEMI:0xa008` for control, requests an I/O region for `lpcctl`, sets flash BBT usage, defaults ECC engine to software, then `nand_scan()` + `mtd_device_register()`.
- Risks/study notes: this driver has a hidden cross-bus dependency on a PCI function even though probe is a platform device; it uses manual allocation/unmap/release paths instead of devm for several resources; `pasemi_hwcontrol()` sends non-`NAND_CMD_NONE` traffic to ALE when `NAND_CLE` is absent, so caller expectations matter.
