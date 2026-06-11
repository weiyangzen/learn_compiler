# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_efuse.c

Source group: `group-003343-b5f0e1985042`
Grouped report: `Docs/researches/groups/group-003343-b5f0e1985042_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_efuse.c`
Purpose: low-level efuse access and shadow-map read support. It reads physical efuse bytes through hardware registers and exposes shadow-map helpers for consumers that want EEPROM-like configuration values.

- Important symbols/configuration: `Efuse_CalculateWordCnts()` counts enabled 16-bit words from a 4-bit mask. `EFUSE_Read1Byte()` and `efuse_OneByteRead()` perform register-sequenced single-byte reads using `EFUSE_CTRL` and polling loops. `EFUSE_ShadowMapUpdate()` refreshes `eeprom_priv->efuse_eeprom_data` from hardware or fills it with `0xFF` on autoload failure. `EFUSE_ShadowRead()` dispatches to 1/2/4-byte shadow readers.
- Dependencies: relies on HAL efuse abstraction (`Hal_GetEfuseDefinition`, `Hal_EfusePowerSwitch`, `Hal_ReadEFuse`) plus register I/O wrappers from `rtw_io.c` (`rtw_read8/16`, `rtw_write8/16`).
- Integration role: this is the storage/configuration reader beneath adapter initialization and any logic that consumes permanent device parameters from `eeprom_priv`.
- Risks: byte/word reads assume valid offsets into `efuse_eeprom_data`; no bounds checks are performed in shadow readers. Polling limits differ (`1000` in loops, but `efuse_OneByteRead()` treats success as `tmpidx < 100`), which may be intentional or a bug. Hardware access is synchronous and blocking with `mdelay(1)`.
- Study notes: distinguish “real efuse” access from “shadow map” access. `EFUSE_ShadowMapUpdate()` is the bridge: after that, higher layers should prefer shadow reads rather than direct register reads.
