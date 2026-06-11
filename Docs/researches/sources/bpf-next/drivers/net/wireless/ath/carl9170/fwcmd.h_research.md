# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/fwcmd.h

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/fwcmd.h`
- Purpose: shared command/response ABI between host driver and CARL9170 firmware.
- `enum carl9170_cmd_oids` enumerates control-plane operations: register reads/writes, reset/reboot, beacon control, TSF read, RX filter, WoL, tally, key management, frequency/RF init, and power-save. It also defines async variants and firmware response/trap IDs.
- Packed command payload structs define exact wire formats: `carl9170_set_key_cmd`, `carl9170_disable_key_cmd`, `carl9170_rf_init`, `carl9170_psm`, `carl9170_rx_filter_cmd`, `carl9170_bcn_ctrl_cmd`, `carl9170_wol_cmd`, plus flexible register list layouts.
- `struct carl9170_cmd_head`, `struct carl9170_cmd`, and `struct carl9170_rsp` are the top-level transport frames. `CARL9170_MAX_CMD_LEN` = 64 and payload length = 60 are key transport constraints reused throughout the driver.
- TX completion ABI is intentionally duplicated: firmware-side `struct carl9170_tx_status` and host-side `_carl9170_tx_status` must stay bit-compatible. The comment explicitly warns about compiler/layout fragility.
- Integration role: `mac.c`, `phy.c`, and `main.c` build these payloads and pass them to helpers like `carl9170_exec_cmd()`. `fwdesc.h` feature bits advertise which command families are supported.
- Risks/study notes: this header is binary-interface critical. Changes to packing, field widths, or enum values would break firmware compatibility. The RX filter semantics are inverted: set bits mean “discard/filter,” which is easy to misuse.
