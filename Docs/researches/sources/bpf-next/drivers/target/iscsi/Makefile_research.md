# Research: sources/bpf-next/drivers/target/iscsi/Makefile

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/target/iscsi/Makefile`
- Build manifest for the software iSCSI target module and optional cxgbit offload subdirectory.
- Important symbols/config: `iscsi_target_mod-y` aggregates protocol/auth/login/ERL/device/TPG/util/configfs/stat/transport sources into `iscsi_target_mod.o`; `obj-$(CONFIG_ISCSI_TARGET_CXGB4)` adds `cxgbit/`.
- Dependencies/integration: driven by `ISCSI_TARGET` and `ISCSI_TARGET_CXGB4` from Kconfig. Study notes: the object list reflects protocol layering, so it is a useful roadmap when tracing login, parameter negotiation, or transport behavior.
