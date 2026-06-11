# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/debugfs.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/debugfs.c`
- Purpose: debugfs controls and introspection for register access, firmware logging, TX stats, runtime PM, deep sleep, chip reset, TX power tables, and SDIO scheduler quota.
- Important symbols: `fops_regval`, `fops_fw_debug`, `fops_pm`, `fops_ds`, `fops_reset`, `mt7921_txpwr()`, `mt7921_init_debugfs()`.
- Dependencies: common mutex wrappers `mt792x_mutex_acquire/release`, MCU helpers for fw log/deep sleep/chip config, and txpower structure layout from `mt7921.h`.
- Integration role: operator-facing diagnostics layer; lets developers inspect firmware-reported TX power SKU tables and toggle power-management behaviors without changing code.
- Risks: raw register write access via debugfs can destabilize hardware; PM toggles are disabled on USB only, so other transports still rely on correct runtime ordering; chip reset path has dual behavior depending on written value.
- Study notes: `txpower_sku` output is one of the clearest places to inspect how EEPROM/user/TMAC power tables are compared in practice.
