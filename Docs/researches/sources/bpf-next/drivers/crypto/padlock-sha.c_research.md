# Research: sources/bpf-next/drivers/crypto/padlock-sha.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/padlock-sha.c`
- Purpose: VIA PadLock SHA1/SHA256 shash driver, with fallback-backed block updates for general CPUs and direct multi-block hardware update variants for VIA Nano.
- Important symbols: `PADLOCK_SHA_DESCSIZE`, `padlock_shash_desc_ctx()` alignment helper, generic update path `padlock_sha_update()`, hardware finup asm for SHA1/SHA256, and Nano-specific update implementations.
- Dependencies: x86 CPU feature checks (`X86_FEATURE_PHE`, `PHE_EN`), fallback `crypto_ahash`, shash import/export state handling, PadLock instruction encodings.
- Integration role: registers either fallback-assisted shash algorithms or Nano-specific multi-part variants depending on CPU model; explicitly refuses newer family `0x07+` CPUs due to self-test failures.
- Risks/study notes: `update()` returns remaining tail bytes rather than `0`, matching block-only shash conventions but easy to misread; import masks the last state word to avoid faulting on malformed state; fallback `init_tfm` enforces matching state sizes between shash and ahash providers.
