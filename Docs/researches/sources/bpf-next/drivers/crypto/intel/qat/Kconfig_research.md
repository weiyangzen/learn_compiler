# Research: sources/bpf-next/drivers/crypto/intel/qat/Kconfig

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/Kconfig`
Purpose: top-level Kconfig for Intel QAT devices and their per-SKU/per-VF variants.

Important symbols/configuration:
- Base hidden `CRYPTO_DEV_QAT` selects broad crypto/compression dependencies.
- Device-specific toggles:
  - PFs: `CRYPTO_DEV_QAT_DH895xCC`, `C3XXX`, `C62X`, `4XXX`, `420XX`, `6XXX`
  - VFs: `DH895xCCVF`, `C3XXXVF`, `C62XVF`
- Optional `CRYPTO_DEV_QAT_ERROR_INJECTION` under `DEBUG_FS`.

Dependencies:
- Mostly `PCI`; some are disallowed on big-endian except `COMPILE_TEST`.
- Base symbol selects symmetric, asymmetric, compression, firmware loader, and CRC8 support.

Integration role:
- Gates the common QAT tree and specific device subdirectories.

Risks:
- The base symbol is non-prompted and is only enabled transitively via concrete device options.

Study notes:
- Compression and crypto are treated as a combined capability surface throughout the config.
