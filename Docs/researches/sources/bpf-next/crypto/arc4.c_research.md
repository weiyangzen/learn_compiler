# Research: sources/bpf-next/crypto/arc4.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/arc4.c`
- Purpose: registers obsolete ARC4 as an `lskcipher` implementation, preserving stream-cipher state across continued requests.
- Important symbols: `crypto_arc4_setkey()` delegates to `arc4_setkey()`, `crypto_arc4_crypt()` copies the initial state into `siv` unless `CRYPTO_LSKCIPHER_FLAG_CONT` is set, and `crypto_arc4_init()` emits a ratelimited warning about obsolete `ecb(arc4)` use.
- Dependencies/integration: depends on `<crypto/arc4.h>` for the actual ARC4 core and `<crypto/internal/skcipher.h>` for `struct lskcipher_alg`; registered as `"arc4"` / `"arc4-generic"` with alias `"ecb(arc4)"`.
- Risks: ARC4 is cryptographically obsolete and the file explicitly warns at init time; the stateful interface means misuse of the continuation flag or `siv` handling can yield incorrect stream position.
- Study notes: this is mostly an adapter layer, not a standalone cipher implementation; both encrypt and decrypt point at the same stream transform routine.
