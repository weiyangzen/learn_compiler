# Research: sources/bpf-next/drivers/tee/optee/optee_rpc_cmd.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/optee_rpc_cmd.h`
- Purpose/integration: Declares kernel-handled OP-TEE RPC command numbers and payload conventions for time, notifications, suspend, SHM alloc/free, I2C, and RPMB flows.
- Key symbols/risks/study notes: `OPTEE_RPC_CMD_*`, `OPTEE_RPC_SHM_TYPE_*`, and RPMB/I2C enums are consumed by `rpc.c` and the transport backends’ RPC dispatchers. This is ABI-facing documentation more than logic; mismatched param interpretation would mis-handle secure-world RPCs.
