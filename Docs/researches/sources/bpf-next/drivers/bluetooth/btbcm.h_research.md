# Research: sources/bpf-next/drivers/bluetooth/btbcm.h

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/btbcm.h`
- Purpose: Broadcom Bluetooth helper interface and packed command payload definitions shared by Broadcom transport drivers.
- Important symbols/configuration: packed structs model vendor command payloads such as `bcm_update_uart_baud_rate`, `bcm_write_uart_clock_setting`, `bcm_set_sleep_mode`, `bcm_set_pcm_int_params`, and `bcm_set_pcm_format_params`; function declarations are available only when `CONFIG_BT_BCM` is enabled, otherwise stubbed.
- Dependencies: expects Bluetooth core types like `struct hci_dev`, `bdaddr_t`, and `struct firmware` from includers; compile-time behavior hinges on `IS_ENABLED(CONFIG_BT_BCM)`.
- Integration role: provides a stable helper API layer for Broadcom-capable transports and keeps payload layouts centralized instead of duplicating vendor command definitions.
- Risks: callers must match these packed layouts exactly to vendor HCI command expectations; stubbed no-op/`-EOPNOTSUPP` behavior under disabled config can hide missing build dependencies if not checked carefully by callers.
- Study notes: this header is mainly about interface shape; the meaningful behavior lives in `btbcm.c`, but these structs tell you what Broadcom vendor command payloads look like.
