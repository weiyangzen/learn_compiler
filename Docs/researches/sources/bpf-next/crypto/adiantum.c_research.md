# Research: sources/bpf-next/crypto/adiantum.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/adiantum.c`
Implements the Adiantum length-preserving encryption template as an `skcipher` instance over a stream cipher plus a 128-bit block cipher. The visible implementation follows the paper’s two-hash-plus-middle-blockcipher structure.

Important symbols: `adiantum_setkey()`, `adiantum_hash_header()`, `adiantum_hash_message()`, `adiantum_crypt()`, `adiantum_supported_algorithms()`, and `adiantum_create()`. The TFM context stores spawned inner transforms plus derived Poly1305/NH subkeys.

Dependencies include XChaCha, Poly1305 core, NH, scatterwalk, and template/spawn APIs. The template only accepts `xchacha12` or `xchacha20` as stream ciphers and block ciphers with 128-bit blocks and usable 256-bit keys.

Integration role: this is a template algorithm registered as `adiantum(streamcipher,blockcipher)`, not a standalone primitive. It relies on the generic template instantiation path in the crypto manager/template layer.

Risks/study notes: correctness depends on exact treatment of the last 16-byte right-hand block and on the scatterlist fast/slow paths producing identical hashes. `req->cryptlen` must be at least 16. The optional third template parameter is now rejected, so old userspace naming conventions would fail.
