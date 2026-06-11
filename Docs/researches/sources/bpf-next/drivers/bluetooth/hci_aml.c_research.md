# Research: sources/bpf-next/drivers/bluetooth/hci_aml.c

Source group: `group-001074-5708da9d71c6`
Grouped report: `Docs/researches/groups/group-001074-5708da9d71c6_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_aml.c`
- Purpose: Amlogic HCI UART/serdev driver that powers up the chip, switches baudrate, downloads split ICCM/DCCM firmware through private TCI commands, configures RF mode, resets the controller, and validates the BDADDR.
- Important symbols/config:
  - TCI/private opcodes: `AML_TCI_CMD_READ/WRITE/UPDATE_BAUDRATE/DOWNLOAD_BT_FW`, vendor opcode `AML_BT_HCI_VENDOR_CMD`.
  - Chip register-style addresses like `AML_OP_UART_MODE`, `AML_OP_RAM_POWER_CTR`, `AML_OP_RF_CFG`, ICCM/DCCM RAM bases.
  - `struct aml_serdev`: serdev-side hardware resources (`enable` GPIO, regulator, LPO clock, firmware name, SoC-specific offsets).
  - `struct aml_device_data`: per-compatible ICCM/DCCM offsets and `is_coex` RF choice.
  - `aml_setup()` sequence: power on -> baudrate update -> firmware download -> RF config -> chip start -> FW version dump -> HCI reset -> BDADDR check.
- Dependencies/integration:
  - Uses serdev + `hci_uart` protocol registration and OF match data.
  - Pulls device resources from firmware properties: `firmware-name`, `vddio`, clock, `enable` GPIO.
  - H4 receive path uses `h4_recv_buf()` and standard `hci_recv_frame()`.
- Risks:
  - Firmware format is custom: header `struct aml_fw_len` followed by ICCM/DCCM blobs with device-specific offsets; bad offsets or lengths will misplace downloads.
  - `aml_send_tci_cmd()` expects an `HCI_EV_CMD_COMPLETE` with a matching private response header; protocol mismatch breaks setup.
  - Power sequencing is explicit and mandatory; failures after power-on rely on later close/shutdown for cleanup.
  - `AML_TCI_CMD_UPDATE_BAUDRATE` and `AML_TCI_CMD_HARDWARE_RESET` share `0xFEF2` in the visible code, worth double-checking during deeper review.
- Study notes:
  - The visible OF match table only distinguishes `w155s2` and `w265s2` by ICCM offset.
  - `AML_BDADDR_DEFAULT` is treated as invalid and maps to `HCI_QUIRK_INVALID_BDADDR`.
