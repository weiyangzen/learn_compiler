# Research: sources/bpf-next/drivers/nfc/st-nci/i2c.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/i2c.c`
Purpose: I2C transport for ST-NCI chips, wrapping NDLC frames over a fixed-size I2C framing convention.

Important symbols/configuration: enable/disable toggles RESET GPIO and IRQ state; `st_nci_i2c_read` reads a 4-byte NDLC/NCI header then payload using the encoded big-endian length; max frame size 250 bytes.

Dependencies/integration: uses `ndlc_probe/remove`, `nfc_phy_ops`, ACPI GPIO mapping for `"reset-gpios"`, and device properties for `ese-present` / `uicc-present`.

Risks/study notes: the receive path treats short reads as fatal transport problems. Error handling in IRQ thread discards bad frames silently after returning `IRQ_HANDLED`, leaving recovery to higher-level NDLC timers or reopen logic.
