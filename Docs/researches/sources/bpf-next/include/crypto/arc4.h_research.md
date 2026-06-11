# Research: sources/bpf-next/include/crypto/arc4.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/arc4.h`
Purpose: ARC4 key schedule and stream generation interface. Key symbols/config: key/block-size macros, `struct arc4_ctx`, `arc4_setkey()`, and `arc4_crypt()`. Dependencies/integration: standalone symmetric stream-cipher primitive. Risks/study notes: ARC4 is legacy/weak cryptography even though this header does not say so; block size `1` reflects stream semantics.
