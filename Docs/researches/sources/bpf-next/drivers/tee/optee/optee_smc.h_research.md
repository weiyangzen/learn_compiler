# Research: sources/bpf-next/drivers/tee/optee/optee_smc.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/optee_smc.h`
- Purpose/integration: SMC conduit ABI definitions for OP-TEE, including SMCCC call IDs, return codes, capability negotiation, shared-memory cache control, thread count query, async notifications, RPC encoding, and protected-memory config.
- Key symbols/risks/study notes: `OPTEE_SMC_CALL_*`, `OPTEE_SMC_RETURN_*`, `OPTEE_SMC_RPC_FUNC_*`, and `OPTEE_SMC_SEC_CAP_*` drive `smc_abi.c`; register comments define exact transport behavior. It is ABI/binary-tooling critical, especially around registered-arg vs physical-pointer calls and RPC resume state preservation.
