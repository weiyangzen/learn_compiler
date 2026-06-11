# Research: sources/bpf-next/net/bluetooth/ecdh_helper.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/ecdh_helper.c`
- Purpose: Wraps kernel KPP/ECDH APIs for Bluetooth SMP-style key generation and shared-secret computation with endian conversion.
- Important symbols: `compute_ecdh_secret`, `set_ecdh_privkey`, `generate_ecdh_public_key`, `generate_ecdh_keys`, helper `swap_digits`.
- Dependencies: `crypto/kpp`, `crypto/ecdh`, scatterlists, async crypto wait helpers.
- Integration role: Normalizes between the crypto subsystem’s big-endian/internal representation and Bluetooth SMP’s little-endian 32-byte private/public/shared key format.
- Risks: `swap_digits` casts byte arrays to `u64 *`, so alignment assumptions matter; on common kernel allocations this is usually fine, but the function is endian/word-size sensitive by design. Error logging uses `pr_err` directly rather than Bluetooth-specific logging.
- Study notes: Public keys are 64 bytes split into X/Y 32-byte coordinates; both coordinates are byte-swapped wordwise before/after crypto operations.
