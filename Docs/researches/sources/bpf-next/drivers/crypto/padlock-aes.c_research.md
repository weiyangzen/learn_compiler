# Research: sources/bpf-next/drivers/crypto/padlock-aes.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/padlock-aes.c`
- Purpose: x86 VIA PadLock AES driver implementing base cipher plus `ecb(aes)` and `cbc(aes)` skcipher algorithms using PadLock instructions.
- Important symbols: `struct cword` control word packed/aligned for hardware, `struct aes_ctx` with aligned expanded keys and encrypt/decrypt cwords, CPU-local `paes_last_cword` cache, and low-level asm helpers `rep_xcrypt_ecb/cbc`.
- Main flow: `aes_set_key()` prepares control words and expanded keys, optionally using software `aes_expandkey()` when hardware extended-key generation is unavailable; encrypt/decrypt entry points use walk helpers and PadLock instructions, with page-boundary copy workarounds for instruction prefetch behavior.
- Dependencies: x86 CPU feature detection, PadLock instruction encoding, crypto cipher/skcipher APIs, per-CPU state.
- Integration role: registers generic `"aes"` plus skcipher ECB/CBC implementations when `X86_FEATURE_XCRYPT` and `X86_FEATURE_XCRYPT_EN` are present.
- Risks/study notes: correctness depends on strict alignment/layout comments in `aes_ctx`; control-word cache invalidation across CPUs is manual; several decrypt paths store `&ctx->cword.encrypt` back into `paes_last_cword`, which is intentional-looking but worth checking when studying key-reset semantics.
