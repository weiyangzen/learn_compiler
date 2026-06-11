# Research: sources/bpf-next/lib/crypto/s390/chacha.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/s390/chacha.h`
- Purpose: s390-specific ChaCha dispatch layer wiring generic library code to the vectorized backend.
- Important symbols/config: `hchacha_block_arch` is forced to `hchacha_block_generic`; `chacha_crypt_arch()` chooses generic vs vector path based on `bytes`, `nrounds`, and `cpu_has_vx()`.
- Dependencies/integration: includes CPU feature checks, FPU helpers, and `chacha-s390.h`; wraps `chacha20_vx()` with `kernel_fpu_begin()/end()` using `KERNEL_VXR`.
- Risks: vector path only supports ChaCha20 and more than one block; state counter is advanced with `round_up(bytes, CHACHA_BLOCK_SIZE) / CHACHA_BLOCK_SIZE`, so callers depend on exact byte-count semantics.
- Study notes: this is the policy layer; assembly does the work, generic code handles unsupported cases.
