# Research: sources/bpf-next/drivers/extcon/extcon-max14526.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-max14526.c`
- Purpose: extcon driver for the MAX14526 MUIC, classifying USB, host/OTG, charger, and MHL-style states from MUIC interrupt status.
- Important symbols: `struct max14526_data`, `max14526_ap_usb_mode()` to initialize switch paths, `max14526_interrupt()` to map raw MUIC states to extcon cable IDs, and small regmap-field abstractions for device ID and DP/DM path bits.
- Integration/deps: I2C regmap, shared threaded IRQ, extcon managed lifecycle, DT compatible `maxim,max14526`.
- Risks/study notes: probe has two visible correctness issues. The vendor-ID mismatch path calls `dev_err_probe()` but does not return, so unsupported chips would continue probing. The extcon allocation error path passes `IS_ERR(priv->edev)` to `dev_err_probe()` instead of `PTR_ERR(priv->edev)`, so the errno is wrong and effectively boolean.
