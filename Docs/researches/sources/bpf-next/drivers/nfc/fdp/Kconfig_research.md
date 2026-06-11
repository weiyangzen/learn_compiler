# Research: sources/bpf-next/drivers/nfc/fdp/Kconfig

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/fdp/Kconfig`
- Purpose: Kconfig for Intel Fields Peak (FDP) NFC drivers.
- Important symbols/config: `NFC_FDP` depends on `NFC_NCI` and selects `CRC_CCITT`; `NFC_FDP_I2C` depends on `NFC_FDP && I2C`.
- Integration/risk/study notes: the split shows a reusable NCI core plus an I2C transport module. Help text indicates module names `fdp` and `fdp_i2c`, matching `Makefile` composition.
