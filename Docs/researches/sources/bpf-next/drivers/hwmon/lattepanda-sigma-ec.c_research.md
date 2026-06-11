# Research: sources/bpf-next/drivers/hwmon/lattepanda-sigma-ec.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/lattepanda-sigma-ec.c`
- Purpose: direct-port hwmon driver for LattePanda Sigma’s embedded controller because ACPI EC support is intentionally absent/broken on this platform.
- Important symbols/config: EC ports `0x62/0x66`, busy-poll helpers `ec_wait_ibf_clear()` / `ec_wait_obf_set()`, `ec_read_reg16()` rollover-safe pair read, DMI gating tables, and module param `force`.
- Dependencies/integration: DMI checks, raw I/O port reservation, platform driver + manually created platform device, and hwmon `with_info` exposing labeled read-only fan and temperature channels.
- Risks: register map is BIOS-version-specific and documented as verified only on BIOS `5.27`; direct EC polling assumes no competing firmware/ACPI user; timeout/polling is fully busy-wait based; no write support even though a duty register is identified.
- Study notes: the comments are part of the design contract here. The driver is intentionally narrow and guarded by DMI so its hardcoded EC map stays bounded to one board/firmware family.
