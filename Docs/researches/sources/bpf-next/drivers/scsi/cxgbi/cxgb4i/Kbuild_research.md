# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/Kbuild

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/Kbuild`
Purpose: cxgb4i-specific kbuild fragment.

Important symbols/configuration:
- Adds include paths for cxgb4 and shared Chelsio library headers.
- Builds `cxgb4i.o` when `CONFIG_SCSI_CXGB4_ISCSI` is enabled.

Dependencies:
- `drivers/net/ethernet/chelsio/cxgb4` and `libcxgb` headers.

Integration role:
- Build glue for the T4 iSCSI offload driver.

Risks:
- No logic beyond include/build wiring.

Study notes:
- Mirrors the T3 Kbuild structure with chipset-specific include roots.
