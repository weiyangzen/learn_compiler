# Research: sources/bpf-next/drivers/firmware/arm_scmi/transports/optee.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/optee.c`
- Purpose: SCMI transport over OP-TEE PTA, supporting either SMT-in-shmem or MSG-in-TEE-shared-memory flows.
- Important symbols: PTA command enum, capability bits `PTA_SCMI_CAPS_*`, `struct scmi_optee_channel`, `struct scmi_optee_agent`, session/capability/channel setup helpers, `invoke_process_smt_channel()`, `invoke_process_msg_channel()`, and transport ops in `scmi_optee_ops`.
- Dependencies/integration/risk/study notes: depends on TEE client APIs, one global OP-TEE agent instance, and either core shmem ops or core msg ops. Integration is single-device/single-service by design. Risks include global singleton lifecycle, best-effort switch to system session, and different behavior depending on whether DT provides `shmem` or transport falls back to dynamic TEE SHM.
