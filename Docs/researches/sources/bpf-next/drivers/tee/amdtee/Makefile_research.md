# Research: sources/bpf-next/drivers/tee/amdtee/Makefile

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/amdtee/Makefile`
- Purpose: build recipe for the AMDTEE provider.
- Important symbols/config: links `core.o`, `call.o`, and `shm_pool.o` into `amdtee.o`.
- Dependencies: core/session logic, PSP call marshalling, and shared-memory pool management are split cleanly.
- Integration role: highlights the provider’s internal layers.
- Risks: none.
- Study notes: `call.c` is firmware protocol marshalling; `core.c` is Linux TEE-device integration.
