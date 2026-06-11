# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-fx2-cmd.h

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-fx2-cmd.h`
**Purpose:** Symbolic constants for FX2 firmware command IDs used across pvrusb2. **Key symbols/config:** `FX2CMD_MEM_WRITE_DWORD`, `FX2CMD_I2C_READ/WRITE`, `FX2CMD_STREAMING_ON/OFF`, power/reset commands, EEPROM/IR queries, and 160xxx-specific demod/sleep commands. **Deps/integration:** included by the encoder/hardware transport code to avoid hardcoding request bytes everywhere. **Risks:** some commands are model-specific, so misuse against the wrong board class would be unsafe. **Study notes:** this header is the compact command dictionary for the USB-side microcontroller protocol.
