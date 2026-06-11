# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-eusb2-repeater.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-eusb2-repeater.c`
- Purpose: Qualcomm PMIC eUSB2 repeater driver that enables regulators, applies PMIC-specific and DT-provided tuning values, and exposes host/device mode workarounds through generic PHY mode-setting.
- Important symbols: `struct eusb2_repeater`, per-compatible `eusb2_repeater_cfg` tables, `eusb2_repeater_init()`, `eusb2_repeater_set_mode()`, and tuning registers like `EUSB2_TUNE_USB2_PREEM`, `EUSB2_TUNE_IUSB2`, and `EUSB2_TUNE_SQUELCH_U`.
- Dependencies/integration: depends on the parent MFD regmap, bulk regulators named per-compatible config, OF properties for board-level tuning, and generic PHY provider registration. It is intended to pair with upstream HS PHY drivers such as `phy-snps-eusb2.c`.
- Risks/study notes: on init timeout/error the visible code does not disable regulators or clear repeater enable. DT squelch tuning only applies if the provided value exactly matches one of the hard-coded `squelch_detector[]` entries.
