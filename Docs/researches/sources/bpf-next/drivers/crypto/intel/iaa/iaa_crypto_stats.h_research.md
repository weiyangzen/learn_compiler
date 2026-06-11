# Research: sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_stats.h

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_stats.h`
Purpose: public interface for optional IAA crypto statistics support.

Important symbols/configuration:
- Guarded by `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS`.
- Declares init/cleanup and all counter update helpers.
- When the config is disabled, every API becomes an inline no-op or returns success.

Dependencies:
- Uses `struct idxd_wq *` in prototypes.
- Intended to be included by IAA request-processing code.

Integration role:
- Lets the rest of the driver call stats hooks unconditionally without scattering `#ifdef`s.

Risks:
- Silent no-op stubs can hide missing stats support during testing if the config is off.

Study notes:
- The header is purely an abstraction layer; all real behavior lives in `iaa_crypto_stats.c`.
