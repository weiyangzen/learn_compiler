# Research: sources/bpf-next/lib/crypto/mips/chacha-core.S

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mips/chacha-core.S`
- Purpose: MIPS assembly implementation of `chacha_crypt_arch` and `hchacha_block_arch`.
- Important symbols/config: register aliases for state words `X0`-`X15`, macros `AXR`, `STORE_ALIGNED`, `STORE_UNALIGNED`, jump-table macros for tail handling, endianness macro `CPU_TO_LE32`. Handles alignment-sensitive XOR and block counter in `NONCE_0`.
- Dependencies/integration: wired into C dispatch via `mips/chacha.h`; expects `struct chacha_state` layout matching the generic C implementation.
- Risks/study notes: tail-byte handling and alignment jump tables are the easiest places for regressions. Counter increment happens in-register and is written back to `state[12]` on exit, so state persistence semantics must match C.
