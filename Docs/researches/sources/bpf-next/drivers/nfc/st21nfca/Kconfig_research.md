# Research: sources/bpf-next/drivers/nfc/st21nfca/Kconfig

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/Kconfig`
Purpose: Kconfig for the ST21NFCA HCI-based core and its I2C transport.

Important symbols/configuration: `NFC_ST21NFCA` selects `CRC_CCITT`; `NFC_ST21NFCA_I2C` depends on `NFC_HCI && I2C && NFC_SHDLC`.

Dependencies/integration: transport selects the shared core; CRC dependency matches the custom byte-stuffed I2C framing in the transport layer.

Risks/study notes: only I2C transport is visible in this subset; build requires the older HCI stack plus SHDLC.
