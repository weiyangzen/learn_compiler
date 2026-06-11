# Research: sources/bpf-next/lib/crypto/powerpc/aes.h

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/powerpc/aes.h`
Purpose: PowerPC AES backend selector and arch-specific wrapper layer. Important symbols/config: under `CONFIG_SPE` it exports SPE assembly entry points and wraps them with `spe_begin()/spe_end()` plus `aes_preparekey_arch()`, `aes_encrypt_arch()`, and `aes_decrypt_arch()`; otherwise it selects POWER8 VSX/vector-crypto paths gated by `have_vec_crypto`, `may_use_simd()`, and `aes_mod_init_arch()`. Dependencies/integration: bridges assembly backends, generic AES helpers, CPU feature detection, preemption/pagefault control, and symbol exports. Risks/study notes: there are two distinct backend families with different key formats, and `rndkey_from_vsx()` exists solely to recover correctness when a VSX-formatted key is used in a non-VSX context; that conversion path is rare but security-sensitive.
