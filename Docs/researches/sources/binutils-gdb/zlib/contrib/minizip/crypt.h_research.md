# Research: sources/binutils-gdb/zlib/contrib/minizip/crypt.h

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/crypt.h`
Purpose: inline implementation of classic PKWARE “traditional” ZIP encryption/decryption helpers used by minizip/unzip.

Important symbols/configuration:
- `CRC32(c, b)` macro updates keys through the zlib CRC table.
- `decrypt_byte()`, `update_keys()`, `init_keys()`.
- `zdecode` and `zencode` macros.
- Optional `crypthead()` under `INCLUDECRYPTINGCODE_IFCRYPTALLOWED` creates the 12-byte encrypted header.

Dependencies:
- `z_crc_t`, `Byte`, and CRC table from zlib.
- `rand()`, `srand()`, `time()` for header generation when enabled.

Integration role:
- Shared low-level crypto primitive for password-protected ZIP read/write paths.

Risks:
- Explicitly only supports legacy PKWARE encryption, not AES/strong encryption.
- Uses old weak ZIP crypto.
- `crypthead()` randomness comes from `rand()` seeded with `time() ^ ZCR_SEED2`, which is not strong.
- Static inline helpers in a header duplicate code into each translation unit.

Study notes:
- `unzip.c` defines `NOUNCRYPT`, so only decryption paths are relevant there; write-side header generation is gated separately.
- The code is historically oriented toward compatibility, not modern security.
