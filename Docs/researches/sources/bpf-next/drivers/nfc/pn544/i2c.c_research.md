# Research: sources/bpf-next/drivers/nfc/pn544/i2c.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn544/i2c.c`
- Purpose: PN544 I2C PHY with both normal HCI-over-SHDLC framing and a vendor firmware-download mode.
- Important symbols: HCI framing constants (`PN544_HCI_I2C_LLC_*`), GPIO names, firmware frame/secure blob structs, `pn544_hci_i2c_platform_init()`, framed read/write helpers, firmware state machine `pn544_hci_i2c_fw_work()`, and the I2C IRQ handler.
- Dependencies: I2C, CRC-CCITT, GPIO descriptors, HCI/LLC core, firmware API, and `pn544_hci_probe()`.
- Integration role: detects EN polarity heuristically, toggles EN/FW GPIOs for HCI vs FW mode, adds/removes len+CRC around SHDLC frames, and implements the transport-specific firmware writer/checker used by the PN544 core callback.
- Risks: firmware blob parsing is largely trust-based and branches by hardware variant (`C2` vs `C3`), so malformed images can corrupt control flow. The resynchronization logic on bad CRC/length is complicated but essential; future edits need to preserve the “flush unread bus data” behavior. EN-polarity autodetection is heuristic and may mis-detect on unusual hardware.
- Study notes: firmware download has three wait states (`WAIT_WRITE_ANSWER`, `WAIT_CHECK_ANSWER`, `WAIT_SECURE_WRITE_ANSWER`) and reports via `nfc_fw_download_done()` once the work item exits.
