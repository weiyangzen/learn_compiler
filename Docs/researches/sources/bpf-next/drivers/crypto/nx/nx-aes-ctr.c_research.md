# Research: sources/bpf-next/drivers/crypto/nx/nx-aes-ctr.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-aes-ctr.c`
Purpose: NX-backed RFC3686 AES-CTR skcipher. Important symbols: `ctr_aes_nx_set_key()`, `ctr3686_aes_nx_set_key()` extracting the 4-byte nonce suffix, `ctr_aes_nx_crypt()` chunking through `nx_build_sg_lists()`, and exported `nx_ctr3686_aes_alg`. Dependencies/integration: uses shared NX context/CPB machinery and Linux CTR constants from `<crypto/ctr.h>`. Risks/study notes: only RFC3686 form is registered here, not bare `ctr(aes)`; the IV is synthesized as nonce || request IV || counter=1; code copies back `csbcpb->cpb.aes_cbc.cv` into the IV, which is a notable cross-structure dependency worth checking against hardware documentation.
