# Research: sources/bpf-next/drivers/soc/tegra/fuse/tegra-apbmisc.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/tegra-apbmisc.c`
Purpose: early APBMISC/strap register support used to derive chip ID, revision, platform, RAM code, and some Tegra194 error-masking control.

Important symbols/configuration:
- Global cached state: `apbmisc_base`, `long_ram_code`, `strapping`, `chipid`.
- Accessors `tegra_read_chipid()`, `tegra_get_chip_id()`, `tegra_get_major_rev()`, `tegra_get_minor_rev()`, `tegra_get_platform()`, `tegra_read_straps()`, `tegra_read_ram_code()`.
- `tegra_is_silicon()` treats pre-Tegra194 parts as always-silicon; later chips inspect platform bits.
- `tegra_init_revision()` maps chip minor revision to `tegra_sku_info.revision`, reads SKU fuse, and records platform.
- DT and ACPI init paths map APBMISC and strapping resources.

Dependencies:
- OF or ACPI resource discovery.
- Early fuse reads for SKU and A03 prime detection.

Integration role:
- Serves as the identity source used by fuse init, SoC registration, and platform-dependent policy.
- Exports `tegra194_miscreg_mask_serror()` to mask in-band errors on Tegra194.

Risks:
- Most accessors only warn if APBMISC state is unavailable; they still return cached zeros.
- `long_ram_code` depends on a DT property and changes RAM-code bitmask width.
- Pre-194 “always silicon” is an intentional simplification, not a generic detector.

Study notes:
- This file and `fuse-tegra.c` together establish all early Tegra identity state.
