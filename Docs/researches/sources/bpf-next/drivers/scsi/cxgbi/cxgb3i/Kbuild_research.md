# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/Kbuild

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/Kbuild`
Purpose: cxgb3i-specific kbuild fragment.

Important symbols/configuration:
- Adds include paths for the cxgb3 net driver and shared Chelsio library headers.
- Builds `cxgb3i.o` when `CONFIG_SCSI_CXGB3_ISCSI` is enabled.

Dependencies:
- Header trees under `drivers/net/ethernet/chelsio/cxgb3` and `libcxgb`.

Integration role:
- Supplies chipset-specific header visibility required by `cxgb3i.c`.

Risks:
- Build breakage if upstream directory layout or header names change.

Study notes:
- This confirms `cxgb3i.c` consumes low-level cxgb3 transport/CPL definitions directly.
