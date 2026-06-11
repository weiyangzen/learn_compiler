# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/core.h

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/core.h`
Shared contract for the `pds_core` subsystem: it defines the main state container `struct pdsc`, queue/CQ/QCQ metadata, VIF/auxiliary structures, state flags, doorbell encoding macros, and all exported function prototypes. Dependencies include devlink/debugfs and the Pensando headers `pds_common.h`, `pds_core_if.h`, `pds_adminq.h`, and `pds_intr.h`; integration role is to bind `main`, `core`, `dev`, `adminq`, `auxbus`, `devlink`, and `fw` around the same queue and recovery model. Study notes: many array sizes and queue semantics assume powers of two; `pdsc_q_info` embeds per-descriptor completion state and buffer metadata, explaining why AdminQ is modeled as a QCQ rather than a bare mailbox.
