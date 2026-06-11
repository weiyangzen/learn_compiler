# Research: sources/bpf-next/drivers/nfc/microread/Kconfig

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/microread/Kconfig`
- Purpose: Kconfig for Inside Secure microread HCI drivers.
- Important symbols/config: `NFC_MICROREAD` core, `NFC_MICROREAD_I2C` depending on `NFC_HCI && I2C && NFC_SHDLC`, and `NFC_MICROREAD_MEI` depending on `NFC_HCI && NFC_MEI_PHY`.
- Integration/risk/study notes: the split mirrors the implementation: one common HCI core plus transport adapters. `select NFC_MICROREAD` on bus-specific configs means transport modules pull in the shared core automatically.
