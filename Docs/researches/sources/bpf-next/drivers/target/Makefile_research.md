# Research: sources/bpf-next/drivers/target/Makefile

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/target/Makefile`
- Build manifest for the generic SCSI target subsystem and its fabric/backend modules.
- Important symbols/config: `target_core_mod-y` lists the composite objects for `target_core_mod.o`; `obj-$(CONFIG_TARGET_CORE)` and `obj-$(CONFIG_TCM_*)` bind Kconfig symbols to modules; fabric directories are added conditionally.
- Dependencies/integration: tightly paired with `drivers/target/Kconfig`; the subordinate `source` entries there match the subdirectory `obj-*` lines here. Study notes: object ordering shows the core layering: configfs/device/fabric/HBA/transport/SPC/SBC/ALUA/stat/xcopy support all land in the base module.
