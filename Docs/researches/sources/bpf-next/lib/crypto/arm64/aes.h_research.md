# Research: sources/bpf-next/lib/crypto/arm64/aes.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/aes.h`
- Purpose: arm64 AES integration layer: key expansion selection, single-block dispatch, CBC-MAC acceleration, exported mode symbols, and CPU feature init.
- Important symbols/config: static keys `have_neon` and `have_aes`; `aes_expandkey_arm64()` chooses generic or CE-assisted schedule generation; `aes_encrypt_arch()` / `aes_decrypt_arch()` dispatch block transforms; `aes_mod_init_arch()` enables static keys based on `ASIMD`/`AES`.
- Dependencies: `<asm/neon.h>`, `<asm/simd.h>`, `<linux/cpufeature.h>`, unaligned helpers, generic AES helpers, and the assembly entry points declared here.
- Integration role: the main bridge between generic lib/crypto AES code and arm64 assembly backends.
- Risks: key expansion uses SIMD availability at expansion time, not only at use time; callers must tolerate fallback-expanded keys being format-compatible. The temporary `ce_aes_expandkey()` export suggests migration in progress.
- Study notes: the decryption key generation comment explains why `__aes_ce_invert()` exists and how the key schedule is transformed for the equivalent inverse cipher.
