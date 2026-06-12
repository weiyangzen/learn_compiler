# Chunk Research: chunk_a92553287bb6_0002

Source path: `sources/uclibc-ng/libcrypt/des_tables.c`
Line range: 4482-4758

## Scope

This chunk covers the end of the static DES lookup data in `des_tables.c`. Lines 4482-4495 finish the fourth `m_sbox[4][4096]` initializer, and lines 4496-4758 define the complete `static const u_int32_t psbox[4][256]` table. The file is included directly by `sources/uclibc-ng/libcrypt/des.c`, so these `static const` symbols are compiled into that translation unit rather than exported as standalone APIs.

## APIs and Data Surface

- `m_sbox[4][4096]`: the chunk begins in the final rows of this 4-by-4096 byte lookup table and closes its initializer. Each entry is a compact 8-bit value used as an index into `psbox`; the surrounding file generated it from pairs of DES S-boxes with reordered input bits.
- `psbox[4][256]`: this chunk defines all four 256-entry 32-bit permutation/S-box output tables. Each table maps the compressed `m_sbox` byte to a 32-bit DES round-function contribution with the P-box permutation already applied.
- There are no functions, macros, or exported declarations in this range. The usable API is purely read-only table data consumed by `do_des()` in `des.c`.

## Control Flow

There is no executable control flow inside the chunk. Runtime control flow reaches this data through `do_des()`:

1. `do_des()` expands the right half of the DES block into `r48l` and `r48r`.
2. It applies the active salt bits and XORs the round subkey words.
3. It performs four grouped S-box/P-box lookups:
   `psbox[0][m_sbox[0][r48l >> 12]]`,
   `psbox[1][m_sbox[1][r48l & 0xfff]]`,
   `psbox[2][m_sbox[2][r48r >> 12]]`,
   and `psbox[3][m_sbox[3][r48r & 0xfff]]`.
4. The four 32-bit values are ORed to form the DES round `f` value before the Feistel swap.

The `m_sbox` table supplies the index normalization and S-box substitution; `psbox` supplies the final 32-bit bit placement for the DES P permutation.

## State

- The tables in this chunk are immutable process-global `static const` data.
- They do not maintain mutable state and do not depend on initialization at runtime in the current checked-in form.
- Because `des_tables.c` is included from `des.c`, symbol visibility is limited to that compilation unit.
- Runtime mutable DES state lives outside this chunk in `des.c`: `en_keysl`, `en_keysr`, `de_keysl`, `de_keysr`, `saltbits`, `old_salt`, `old_rawkey0`, and `old_rawkey1`.

## Dependencies

- Depends on `u_int32_t` and `u_char` typedefs supplied by headers included before `des_tables.c` in `des.c` (`sys/types.h` and related system headers).
- Semantically depends on DES S-box and P-box definitions shown earlier in the disabled generator section of `des_tables.c`.
- Consumed by `do_des()` in `sources/uclibc-ng/libcrypt/des.c`.
- Indirectly affects public crypt entry points in `des.c`: `setkey()`, `encrypt()`, and `__des_crypt()`, because each ultimately calls DES round logic that uses these tables.

## Risks and Edge Cases

- Table integrity is critical: a single incorrect constant changes DES output while still compiling cleanly. There is no local checksum, generation-time assertion, or runtime validation in this chunk.
- Index safety depends on cross-table shape. `m_sbox` entries must stay within `0..255`; `psbox` has exactly 256 entries per group. The chunk does not enforce this contract.
- The table values encode DES bit numbering and P-box placement. Porting or regenerating them with different endian assumptions or bit-order conventions would silently break compatibility with traditional DES `crypt(3)` hashes.
- The implementation uses table lookups keyed by secret-dependent round data. That is standard for this legacy DES implementation but is not constant-time on cache-based architectures.
- `des.c` comments note reentrancy problems in surrounding mutable state. This chunk is read-only and reentrant by itself, but it participates in a non-reentrant DES implementation.

## Unresolved Cross-Chunk References

- Earlier chunks define the beginnings of `m_sbox` and all other generated tables: `ip_maskl`, `ip_maskr`, `fp_maskl`, `fp_maskr`, `key_perm_maskl`, `key_perm_maskr`, `comp_maskl`, and `comp_maskr`.
- The disabled generator earlier in `des_tables.c` explains how `m_sbox` and `psbox` are generated from `sbox`, `pbox`, and `bits32`; this chunk only contains generated output.
- `do_des()` in `des.c` is the main behavioral consumer and should be reviewed with these tables to understand full DES round semantics.
- Public API behavior and input encoding are outside this chunk in `__des_crypt()`, `setkey()`, and `encrypt()`.
