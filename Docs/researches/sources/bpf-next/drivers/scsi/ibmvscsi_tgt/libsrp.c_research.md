# Research: sources/bpf-next/drivers/scsi/ibmvscsi_tgt/libsrp.c

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/libsrp.c`
- Purpose: reusable SRP helper library for target-side IU allocation and SRP data descriptor handling.
- Important symbols/config: pool/ring allocators `srp_target_alloc()` / `srp_target_free()`, IU object queue `srp_iu_get()` / `srp_iu_put()`, and descriptor/data helpers `srp_transfer_data()`, `srp_data_length()`, `srp_get_desc_table()`.
- Dependencies: DMA coherent allocation, `kfifo`, scatterlist DMA mapping, `scsi/srp.h`, and target command layout from `ibmvscsi_tgt.h`.
- Integration role: `ibmvscsi_tgt.c` uses this file to provision per-request IU buffers and to walk direct/indirect SRP descriptors when moving data between the client’s remote memory and the target-core scatterlist.
- Risks: indirect descriptors can require an extra DMA-coherent fetch of the descriptor table; `srp_transfer_data()` assumes descriptor layout offsets derived from `add_cdb_len` and `buf_fmt`; failures during SG mapping or external indirect-table fetch abort the transfer path quickly.
- Study notes: `srp_direct_data()` and `srp_indirect_data()` are the core protocol decoders; `srp_get_desc_table()` is intentionally lightweight and only infers direction and total length, not full semantic validation.
