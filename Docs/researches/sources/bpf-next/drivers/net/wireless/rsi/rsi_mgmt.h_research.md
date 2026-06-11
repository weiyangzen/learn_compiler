# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_mgmt.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_mgmt.h`
- Purpose: central RSI wireless management/firmware ABI header. It defines frame types, bitfields, queue/rate/channel constants, EEPROM/WoWLAN/power-save knobs, and the packed request/response structs exchanged with firmware.
- Important symbols: `enum cmd_frame_type`, `struct rsi_cmd_desc*`, `struct rsi_vap_caps`, `struct rsi_set_key`, `struct rsi_request_ps`, `struct rsi_bgscan_*`, plus helpers like `rsi_get_queueno()`, `rsi_get_length()`, `rsi_set_len_qno()`. Dependencies are `rsi_boot_params.h`, `rsi_main.h`, Linux 802.11 types, and endian helpers.
- Integration/risk/study notes: this is ABI-critical because nearly every packed struct layout and bit position must match device firmware exactly. Risks are silent breakage from padding/endianness mistakes, duplicated/overloaded bit values across contexts, and many magic constants with little local validation. Study it as the contract layer for all RSI mgmt/data control paths.
