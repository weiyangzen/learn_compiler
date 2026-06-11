# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_parameters.h

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_parameters.h`
- Purpose: shared ABI-like header for iSCSI negotiation code, defining parameter structures (`iscsi_param`, `iscsi_extra_response`), string constants, initial defaults, type/scope/sender/range/state flags, and function prototypes.
- Important symbols/config: protocol key names (`AUTHMETHOD`, `MAXRECVDATASEGMENTLENGTH`, `RDMAEXTENSIONS`, etc.), default values (`INITIAL_*`), and macro families for interpreting parameter metadata and state (`IS_TYPE_*`, `IS_TYPERANGE_*`, `IS_PSTATE_*`, `SET_PSTATE_*`).
- Dependencies/integration/risk/study: includes `<scsi/iscsi_proto.h>` for limits like `KEY_MAXLEN`; this header is the central contract for negotiation logic, ConfigFS/stat code using `NONE`, and TPG setup code updating `AuthMethod`; risks are semantic drift if string constants or state bits change, because most `.c` files compare by literal key name instead of enums.
