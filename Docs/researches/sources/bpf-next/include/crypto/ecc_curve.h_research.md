# Research: sources/bpf-next/include/crypto/ecc_curve.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/ecc_curve.h`
Purpose: elliptic-curve metadata and point representation for ECC/ECDH code. Key symbols/config: `ecc_point`, `ecc_curve`, `ecc_get_curve()`, and `ecc_get_curve25519()`. Dependencies/integration: provides curve lookup and domain parameter access for higher-level ECC code. Risks/study notes: comments note that `p` may include appended Barrett-reduction `mu`, so consumers must know the representation, not treat arrays as pure field elements blindly.
