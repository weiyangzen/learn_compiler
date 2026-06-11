# Research: sources/bpf-next/lib/crypto/s390/aes.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/s390/aes.h`
s390 AES arch glue using CPACF KM instructions, with separate static keys for AES-128/192/256, raw-key storage optimization in `aes_preparekey_arch()`, helper `aes_crypt_s390()`, and generic fallback when a key size or CPU feature is unavailable. Dependencies are `asm/cpacf.h`, CPACF query/test helpers, and generic AES expansion/en/decrypt; notable risk is low, but the split between raw-key fast path and expanded-key fallback means callers must tolerate both storage strategies in the same key union.
