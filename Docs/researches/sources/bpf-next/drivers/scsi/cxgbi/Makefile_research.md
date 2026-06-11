# Research: sources/bpf-next/drivers/scsi/cxgbi/Makefile

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/Makefile`
Purpose: top-level build rules for Chelsio iSCSI offload code.

Important symbols/configuration:
- Adds `drivers/net/ethernet/chelsio/libcxgb` to include path.
- Builds shared `libcxgbi.o` plus the chipset-specific subdirectory based on `CONFIG_SCSI_CXGB3_ISCSI` or `CONFIG_SCSI_CXGB4_ISCSI`.

Dependencies:
- Kernel kbuild variables and the shared library object `libcxgbi.o`.

Integration role:
- Wires common iSCSI offload support together with either T3 or T4 transport-specific code.

Risks:
- Shared-object linkage means API drift between `libcxgbi` and subdrivers would surface at compile or runtime.

Study notes:
- This layout implies `cxgb3i.c` is not standalone; a substantial amount of behavior lives in the shared library.
