# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_bsg.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_bsg.h`
- Purpose: numeric command definitions for qla4xxx vendor BSG requests and diagnostic subcommands.
- Important symbols/config: `QLISCSI_VND_*` request IDs and `QL_DIAG_CMD_*` diagnostic subcodes.
- Dependencies: consumed by `ql4_bsg.c` and userspace tooling that issues BSG requests.
- Integration role: defines the external command surface for vendor-specific management operations.
- Risks: pure ABI constants; mismatches with userspace tools would break management flows.
- Study notes: the enum values are sparse and grouped by operation family; pair them with switch statements in `ql4_bsg.c`.
