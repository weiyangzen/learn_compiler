# Research: sources/bpf-next/drivers/mfd/cs47l90-tables.c

Source group: `group-002288-971aa0a8f785`
Grouped report: `Docs/researches/groups/group-002288-971aa0a8f785_research.md`

## `sources/bpf-next/drivers/mfd/cs47l90-tables.c`
Purpose: regmap metadata and silicon patch data for the Cirrus CS47L90 MFD/audio codec. The file defines the default 16-bit register image, identifies readable/volatile ranges for 16-bit and 32-bit access paths, and exports four `regmap_config` variants for SPI/I2C plus a `cs47l90_patch()` helper.

Important symbols/configuration:
- `cs47l90_reva_16_patch[]`: ordered `reg_sequence` workaround applied through `regmap_register_patch()` to `madera->regmap`.
- `cs47l90_reg_default[]`: very large `reg_default` table establishing cache/reset defaults for clocks, FLLs, AIFs, mixers, DSP/FX, GPIO, IRQ masks, ANC/FCL/FCR coefficients, etc.
- `cs47l90_is_adsp_memory()`: whitelists 32-bit DSP memory windows by raw address range.
- `cs47l90_16bit_readable_register()` / `_volatile_register()`: exhaustive switch-based policy for the 16-bit register map.
- `cs47l90_32bit_readable_register()` / `_volatile_register()`: policy for write sequencer, OTP, DSP config/error registers, plus ADSP memory windows.
- Exported configs: `cs47l90_16bit_spi_regmap`, `cs47l90_16bit_i2c_regmap`, `cs47l90_32bit_spi_regmap`, `cs47l90_32bit_i2c_regmap`. SPI variants use `pad_bits = 16`; 32-bit variants use `reg_stride = 2`; all use big-endian formatting and `REGCACHE_MAPLE`.

Dependencies/integration:
- Depends on regmap core, Linux device/module infrastructure, and the shared Madera register namespace from `<linux/mfd/madera/{core,registers}.h>` plus local `"madera.h"`.
- Intended to be consumed by the Madera core/transport drivers through `struct madera` fields `regmap` and `regmap_32bit`.

Risks:
- The readable-register whitelist is manually curated and extremely large; omissions or stale constants can create silent access failures.
- Default IRQ masks are all `0xffff`, so interrupt enablement depends on later driver stages.
- The patch is revision-specific by naming, but this file itself does not gate by hardware revision.
- ADSP memory windows are hardcoded address ranges; any mismatch with silicon layout breaks 32-bit access classification.

Study notes:
- The file is mostly declarative; the main logic is regmap policy selection.
- Compare the 16-bit default table with the patch sequence to see which reset defaults are intentionally overridden at probe.
- The distinction between transport-level formatting (`pad_bits`, `val_bits`, `reg_stride`) and logical readable/volatile policy is the key structural pattern here.
