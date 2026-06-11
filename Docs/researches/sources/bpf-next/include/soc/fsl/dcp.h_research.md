# Research: sources/bpf-next/include/soc/fsl/dcp.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/dcp.h`
Tiny definition header for NXP DCP protected AES key slot handles intended for `crypto_skcipher_setkey()`. It provides symbolic slot IDs and the special `UNIQUE`/`OTP` selectors.

Integration role is a narrow crypto-driver contract. Risk is low; the main caveat is that the constants are semantic handles, not actual key bytes. Study note: `DCP_PAES_KEYSIZE` being `1` strongly implies callers pass an encoded selector rather than a normal AES key buffer.
