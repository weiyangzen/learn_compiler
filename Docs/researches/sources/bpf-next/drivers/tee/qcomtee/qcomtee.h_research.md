# Research: sources/bpf-next/drivers/tee/qcomtee/qcomtee.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/qcomtee.h`
- Purpose/integration: Internal umbrella header for the Qualcomm TEE driver; defines top-level driver/context structures plus cross-file prototypes for async handling, object conversion, memory objects, and user-object request plumbing.
- Key symbols/risks/study notes: `struct qcomtee` holds the teedev, pool, driver-private context, async workqueue, exported-object xarray, and QTEE version; `struct qcomtee_context_data` carries per-client object/request tables. This header makes the driver’s architecture clear: object-centric invocation with separate user, memory, and primordial object families.
