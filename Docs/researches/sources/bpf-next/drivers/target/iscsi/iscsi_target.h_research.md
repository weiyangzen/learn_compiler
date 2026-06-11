# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target.h

Source group: `group-003353-faa14b357d8d`
Grouped report: `Docs/researches/groups/group-003353-faa14b357d8d_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target.h`
- Purpose: Public header for the target-core iSCSI implementation, exposing lifecycle, portal, session, queue, and transport-facing APIs to sibling source files and alternate transports like `cxgbit`.
- Important symbols/config: prototypes for TIQN/NP management, reject/dataout/logout/session helpers, RX/TX thread entry points, close/stop functions, exported globals (`iscsit_global`, caches, `sess_ida`, `auth_id_lock`), and `iscsi_ops`.
- Dependencies: forward declarations for core iscsit structs plus basic kernel types and locking primitives.
- Integration role: This is the narrow interface that lets transport-specific code call back into generic target-core logic without including full internal definitions everywhere. `cxgbit_target.c` visibly relies on many of these entry points.
- Risks and study notes: The header is small, but the signatures define the transport contract surface. When tracing behavior across this subset, it is the quickest map of which generic functions `cxgbit` is expected to reuse versus replace.
