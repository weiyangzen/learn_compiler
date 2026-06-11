# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_iscsi.h

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be_iscsi.h`
Purpose: public internal header for the iSCSI-facing portion of the `be2iscsi` driver.

Important symbols/configuration:
- Declares interface lifecycle/config APIs, session/connection/endpoint operations, stats getter, and offload entry points.
- Pulls in `be_main.h` and `be_mgmt.h`, so this header sits above core HBA and management layers.

Dependencies:
- Depends on type definitions from the rest of the driver, especially `struct beiscsi_hba`, `struct beiscsi_conn`, and libiscsi-facing types.

Integration role:
- Provides the callable surface used by other driver units to register or invoke transport operations.

Risks:
- Minimal by itself; the main concern is that many declarations expose cross-module coupling to types defined elsewhere.

Study notes:
- Use this as the entry-point index for the iSCSI transport layer after reading `be_iscsi.c`.
