# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_skcipher.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_skcipher.c`
Purpose: Linux skcipher frontend for NITROX SE firmware-backed AES/3DES modes. Important symbols: `flexi_cipher_table`, context init/exit, `nitrox_skcipher_setkey()`, `nitrox_skcipher_crypt()`, CBC-specific IV callback handling, algorithm table `nitrox_skciphers[]`. Dependencies: kernel crypto skcipher API, NITROX device/context allocation helpers, request manager API from `nitrox_req.h`. Integration role: binds standard crypto names (`cbc(aes)`, `xts(aes)`, `rfc3686(ctr(aes))`, etc.) to NITROX request construction and async completion. Risks/study notes: ECB algorithms still advertise `ivsize = AES_BLOCK_SIZE`/`DES3_EDE_BLOCK_SIZE`; callback path maps IV from src/dst tail and allocates `iv_out` for in-place CBC decrypt; unsupported cipher names are matched by string lookup, so registration/name drift would break setkey.
