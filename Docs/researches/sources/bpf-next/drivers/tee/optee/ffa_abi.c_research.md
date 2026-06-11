# Research: sources/bpf-next/drivers/tee/optee/ffa_abi.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/ffa_abi.c`
- Purpose/integration: FF-A transport backend for OP-TEE; owns FF-A shared-memory handle tracking, param marshaling, yielding-call/RPC loop, protected-memory lend/reclaim, async notification setup, and driver probe/remove for the FF-A secure partition.
- Key symbols/risks/study notes: `shm_rhash` maps `global_id -> tee_shm` under `optee->ffa.mutex`; `optee_ffa_{from,to}_msg_param()` translate `tee_param` to FF-A `fmem`; `optee_ffa_yielding_call()` handles `TEEC_ERROR_BUSY`, RPC resume, and secure-thread queueing; probe gates features via `OPTEE_FFA_*` capability exchange. Watch lifetime/order bugs around `optee_shm_rem_ffa_handle()` before reclaim, reliance on `shm->offset == 0` for argument buffers, and error paths that partially unregister/reclaim protected memory.
