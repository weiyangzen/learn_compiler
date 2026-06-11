# Research: sources/bpf-next/include/crypto/des.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/des.h`
Purpose: DES and 3DES context definitions, block operations, and key expansion APIs. Key symbols/config: key/block sizes, expanded-key sizes, `des_ctx`, `des3_ede_ctx`, block encrypt/decrypt functions, and key expansion helpers returning `-EINVAL`/`-ENOKEY`. Dependencies/integration: standalone primitive layer for DES-family modes. Risks/study notes: comments distinguish weak-key rejection from invalid-key rejection, with FIPS mode tightening 3DES behavior.
