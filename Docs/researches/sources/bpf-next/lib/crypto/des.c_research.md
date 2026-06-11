# Research: sources/bpf-next/lib/crypto/des.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/des.c`
- Purpose: table-driven DES and 3DES EDE implementation with key expansion and block encrypt/decrypt routines.
- Important symbols/config: large static tables `pc1`, `rs`, `pc2`, S-boxes `S1`-`S8`; macros `IP`, `FP`, `ROUND`, `DES_PC2`; functions `des_ekey()`, `dkey()`, `des_encrypt()`, `des_decrypt()`, `des3_ede_expand_key()`, `des3_ede_encrypt()`, `des3_ede_decrypt()`.
- Dependencies/integration: uses crypto DES context types from `<crypto/des.h>` and internal verification helpers from `<crypto/internal/des.h>`. Exported for kernel crypto consumers.
- Risks/study notes: `des_expand_key()` rejects weak keys with `-ENOKEY`, while the decryption-key path used inside 3DES skips weak-key checking itself. This is classic table-heavy code, so side-channel properties are weaker than modern constant-time primitives.
