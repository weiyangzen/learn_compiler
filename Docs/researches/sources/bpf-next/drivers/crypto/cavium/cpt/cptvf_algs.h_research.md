# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_algs.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_algs.h`
- Purpose: algorithm-side request/context definitions for CPT “flexi crypto” style commands.
- Important symbols/config: opcode/key constants, `DMA_MODE_FLAG`, cipher/key enums, `union encr_ctrl`, `struct fc_context`, `struct cvm_*_ctx`, `struct cvm_req_ctx`, and `cptvf_do_request()` prototype.
- Integration/study notes: this bridges Linux crypto requests to the low-level request-manager format. The endian-sensitive `union encr_ctrl` is the core command ABI field to study when decoding hardware request semantics.
