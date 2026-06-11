# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_msg_priv.h

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_msg_priv.h`
- Purpose: private wire-protocol definition header for AIE2 firmware messaging.
- Important symbols/configuration: opcode enum `aie2_msg_opcode`, status enum `aie2_msg_status`, packed request/response structs for context lifecycle, telemetry, exec buffers, runtime config, async events, command chains, debug BO sync/config, and app health. Also defines constants like `MAX_CHAIN_CMDBUF_SIZE`, `MAX_NUM_CUS`, `PRIORITY_*`, `EXEC_NPU_TYPE_*`.
- Dependencies/integration: consumed directly by `aie2_message.c`, `aie2_error.c`, and context-management code; field layouts must match firmware ABI exactly.
- Risks: this is ABI-critical. Many structs are `__packed`, variable-length payload conventions are encoded manually, and magic opcode/status values are stable contract points. A host/firmware version skew here would manifest as broken mailbox transactions rather than compile errors.
- Study notes: the header clearly separates management, execution, async-event, and health-report message families. It also exposes which features are protocol-level concepts versus host-only policy, e.g. command-chain slot formats and telemetry type taxonomy.
