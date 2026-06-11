# Research: sources/bpf-next/drivers/tee/amdtee/amdtee_if.h

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/amdtee/amdtee_if.h`
- Purpose: defines the host-to-secure-world ABI for AMDTEE; comments explicitly say these layouts must match the TEE side.
- Important symbols/config: `struct tee_operation`, `union tee_op_param`, memref/value parameter encodings, scatter/gather descriptors (`tee_sg_desc`, `tee_sg_list`), and command payload structs for map/unmap shared memory, load/unload TA, open/close session, invoke command.
- Dependencies: plain fixed-width integer types only, suitable for a firmware ABI contract.
- Integration role: this header is the serialization boundary between Linux and AMD secure OS.
- Risks: ABI drift is the major risk; sizes, alignment, and semantics must remain exactly synchronized with firmware. `TEE_MAX_SG_DESC` and `TEE_MAX_PARAMS` are hard limits that upstream code must respect.
- Study notes: this file is the best starting point for understanding what PSP commands in `call.c` are actually sending.
