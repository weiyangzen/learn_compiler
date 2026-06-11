# Research: sources/bpf-next/drivers/tee/optee/Makefile

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/optee/Makefile`
- Purpose: build recipe for OP-TEE.
- Important symbols/config: links `core.o`, `call.o`, `notif.o`, `rpc.o`, `protmem.o`, `supp.o`, `device.o`, `smc_abi.o`, `ffa_abi.o`; adds include path for tracing in `smc_abi.o`.
- Dependencies: shows OP-TEE is decomposed into call marshaling, supplicant, RPC, notification, and ABI backends.
- Integration role: maps the provider’s internal architecture.
- Risks: none in file.
- Study notes: the presence of both `smc_abi.o` and `ffa_abi.o` matches the dual registration path in `core.c`.
