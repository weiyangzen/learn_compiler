# Research: sources/bpf-next/lib/crypto/md5.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/md5.c`
- Purpose: MD5 hash and HMAC-MD5 library implementation with optional arch block transform override.
- Important symbols/config: `md5_iv`, boolean functions `F1`-`F4`, `MD5STEP`, `md5_block_generic()`, `md5_update()`, `__md5_final()`, `md5_final()`, one-shot `md5()`, HMAC key prep/init/final helpers. `CONFIG_CRYPTO_LIB_MD5_ARCH` may replace `md5_blocks`.
- Dependencies/integration: uses `<crypto/md5.h>`, `<crypto/hmac.h>`, endian conversion helpers, `REPEAT_BYTE()`, and exports both hash and HMAC APIs.
- Risks/study notes: implementation is conventional Merkle-Damgard buffering. `__md5_final()` writes the length field via a cast to `__le64 *`, so alignment assumptions come from the internal buffer layout. MD5/HMAC-MD5 remain for compatibility, not modern security.
