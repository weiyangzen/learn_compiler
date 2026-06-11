# Research: sources/bpf-next/drivers/scsi/cxgbi/Kconfig

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/Kconfig`
Purpose: top-level Kconfig aggregator for Chelsio iSCSI offload drivers.

Important symbols/configuration:
- Only two `source` lines, pulling in `cxgb3i` and `cxgb4i` subdriver Kconfig files.

Dependencies:
- Kconfig inclusion mechanism.

Integration role:
- Ensures both T3 and T4 Chelsio iSCSI drivers appear under the SCSI configuration tree.

Risks:
- No local logic; correctness depends on included sub-Kconfig files.

Study notes:
- This file is purely composition, not policy.
