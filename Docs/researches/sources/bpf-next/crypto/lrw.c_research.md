# Research: sources/bpf-next/crypto/lrw.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/lrw.c`
Purpose: skcipher template for LRW wide-block tweak mode over a block cipher, typically ECB-backed. Important symbols: `lrw_setkey()` splits data key from tweak key and builds GF(2^128) tables, `lrw_next_index()` increments the tweak counter while returning the changed-bit index, and `lrw_xor_tweak()` applies/removes whitening around the child cipher. Dependencies: `gf128mul_*`, `be128` helpers, skcipher walk API, and a child cipher with 16-byte block size and zero IV size. Integration role: registers `lrw(<cipher>)` instances as a mode wrapper. Risks/study notes: only blocksize-16 ciphers are accepted; IV is mutated on the second pass for incremental sector-style processing, so callers must understand IV statefulness.
