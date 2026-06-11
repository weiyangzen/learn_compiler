# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_hal.h

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_hal.h`
- Purpose: hardware/firmware-facing constants, register addresses, bootloader protocol definitions, descriptor layouts, and HAL function prototypes.
- Important symbols/config: device opmodes, watchdog/reset registers, USB/SDIO/GSPI related addresses, bootloader command constants, firmware offsets, packed descriptor structs (`rsi_mgmt_desc`, `rsi_data_desc`, `rsi_bt_desc`), and `rsi_hal_device_init()` / packet-prep/send prototypes.
- Integration role: shared protocol/ABI contract for bring-up, firmware download, descriptor construction, and transport-independent send logic.
- Dependencies: consumed broadly by transport code, management code, and firmware-loader code not shown here.
- Risks: this header mixes many unrelated ABI surfaces; incorrect constants or descriptor layouts would break device communication in hard-to-debug ways.
- Study notes: pair this with `rsi_91x_mgmt.c` and transport files to map frame types and reset sequences.
