# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_algs.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_algs.h`
- Purpose: shared ABI and context definitions for VF crypto request construction.
- Important symbols: request type/major opcode/cipher/mac enums, `union otx_cpt_encr_ctrl`, `struct otx_cpt_fc_ctx`, request context `struct otx_cpt_req_ctx`, AEAD/skcipher context structs, crypto init/exit prototypes.
- Dependencies: crypto hash API and common mailbox types.
- Integration role: defines the software-to-firmware request context layout copied into CPT command buffers.
- Risks: these packed control words are firmware ABI; wrong field packing or endian conversion will break encryption/HMAC semantics.
- Study notes: `otx_cpt_fc_ctx` is the per-request context blob most frequently marshalled into hardware commands.
