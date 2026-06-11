# Research: sources/bpf-next/drivers/tee/optee/rpc.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/rpc.c`
- Purpose/integration: Common RPC dispatcher for OP-TEE, serving kernel-side commands directly or forwarding unsupported/supplicant-owned work to tee-supplicant.
- Key symbols/risks/study notes: Handles time, notification wait/send, sleep, optional I2C, supplicant SHM alloc/free helpers, and optional in-kernel RPMB routing via `rpmb_dev`; entry point is `optee_rpc_cmd()`. Watch parameter validation carefully: most handlers treat any shape mismatch as `TEEC_ERROR_BAD_PARAMETERS`, and RPMB routing correctness depends on `optee->in_kernel_rpmb_routing`.
