# Research: sources/bpf-next/drivers/accel/Makefile

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/Makefile`
- Purpose: Kbuild mapping from per-driver config symbols to accel subdirectories.
- Important symbols/configuration: `obj-$(CONFIG_DRM_ACCEL_AMDXDNA) += amdxdna/` and peers for other vendors.
- Dependencies/integration: entered only if the parent `drivers/Makefile` descends into `accel/`; individual objects depend on the corresponding Kconfig symbols.
- Risks: minimal; this is a manifest-like file, but a wrong symbol/subdir pairing would completely orphan a driver from the build.
- Study notes: `amdxdna` is built as one composite module from its local `Makefile`.
