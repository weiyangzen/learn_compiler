# Research: sources/bpf-next/drivers/nfc/pn544/Kconfig

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn544/Kconfig`
- Purpose: build configuration for the PN544 HCI core and its I2C/MEI transports.
- Important symbols/config: base `CONFIG_NFC_PN544` selects `CRC_CCITT`; `CONFIG_NFC_PN544_I2C` depends on `NFC_HCI`, `I2C`, `NFC_SHDLC`; `CONFIG_NFC_PN544_MEI` depends on `NFC_HCI` and `NFC_MEI_PHY`.
- Dependencies: HCI stack plus transport-specific prerequisites.
- Integration role: controls whether the HCI core and each bus binding are built.
- Risks: none at runtime, but the core assumes HCI/LLC layers unavailable in the NCI-based drivers above.
- Study notes: unlike PN533/NXP-NCI, PN544 is an HCI stack with explicit firmware-download support in the I2C path.
