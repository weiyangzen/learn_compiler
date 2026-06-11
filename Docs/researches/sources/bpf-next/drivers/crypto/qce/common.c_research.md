# Research: sources/bpf-next/drivers/crypto/qce/common.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/common.c`
- Purpose: low-level QCE hardware programming layer for ahash, skcipher, and AEAD requests, plus status/version helpers.
- Important symbols: MMIO helpers `qce_read/write`, config register builder `qce_config_reg()`, auth/encryption config encoders `qce_auth_cfg()` and `qce_encr_cfg()`, per-type register setup routines, and `qce_check_status()`.
- Dependencies: `regs-v5.h` register definitions, per-algorithm request/context headers, compile-time feature gates for SHA/SKCIPHER/AEAD.
- Integration role: central bridge from generic crypto request contexts to CE v5 register programming; called via `qce_start()` from algorithm frontends.
- Risks/study notes: endian conversion is asymmetric across different paths and easy to get wrong; CCM programming is split between encryption and auth register blocks; XTS IV byte reversal in `qce_xts_swapiv()` is hardware-specific and critical to interoperability.
