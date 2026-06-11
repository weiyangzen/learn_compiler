# Research: sources/bpf-next/drivers/mtd/ubi/Kconfig

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/ubi/Kconfig`
- Purpose: configuration surface for UBI core and optional UBI-related drivers/features.
- Important symbols/configuration: `MTD_UBI` main tristate; tunables `MTD_UBI_WL_THRESHOLD` and `MTD_UBI_BEB_LIMIT`; optional `MTD_UBI_FASTMAP`, `MTD_UBI_GLUEBI`, `MTD_UBI_BLOCK`, `MTD_UBI_FAULT_INJECTION`, `MTD_UBI_NVMEM`.
- Dependencies: selects `CRC32`; feature-specific deps include `BLOCK`, `FAULT_INJECTION_DEBUG_FS`, and `NVMEM`.
- Integration role: defines which UBI source files are compiled and which runtime behaviors are enabled, especially fast attach, block-device exposure, and extra integration drivers.
- Risks: several options materially change on-flash or runtime behavior. `FASTMAP` is marked experimental in the help text; `BLOCK` is read-only by design; `BEB_LIMIT` and wear-level threshold affect space reservation and lifetime behavior.
- Study notes: this file is the policy/control plane; it explains why optional objects appear in the UBI Makefile.
