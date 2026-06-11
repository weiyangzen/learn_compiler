# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.h`
- Purpose: shared request-manager ABI for VF submission/completion.
- Important symbols: SG count limits, request opcode/control unions, software command words, SG component format, pending queue structs, `struct otx_cpt_req_info`, `struct otx_cpt_info_buffer`, and `do_request_cleanup()`.
- Dependencies: crypto async request types, PCI/DMA types, hardware result/instruction types.
- Integration role: defines the in-memory software representation that `otx_cptvf_algs.c` fills and `otx_cptvf_reqmgr.c` consumes.
- Risks: fixed SG limits (`50` in, `50` out) are hard caps on request complexity; cleanup must match exactly how buffers were DMA-mapped.
- Study notes: `do_request_cleanup()` is the common unmap/free helper used after both success and failure paths.
