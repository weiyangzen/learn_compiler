# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw.c`
- Purpose: implements the firmware mailbox transport, completion tracking, TLV message send/receive paths, firmware capability parsing, heartbeat handling, coredump/QSFP/sensor/log/update protocols, and mailbox self-test.
- Important symbols/configuration: `__fbnic_mbx_wr_desc()` and `__fbnic_mbx_rd_desc()` encode the BAR4 descriptor protocol; `fbnic_mbx_map_msg()`/`fbnic_mbx_process_{tx,rx}_msgs()` manage DMA-backed mailbox rings; completion slots are keyed by message type via `fbnic_mbx_set_cmpl_slot()` and `fbnic_fw_get_cmpl_by_type()`; `fbnic_fw_tlv_parser[]` is the dispatch table from incoming TLV message type to parser callback.
- Dependencies: DMA mapping, page allocation, CSR/mailbox definitions from `fbnic_csr.h`, TLV helpers/types from `fbnic_tlv.h`, firmware log buffer code, and device state fields in `fbnic_dev`.
- Integration role: this is the control-plane backbone. Devlink flash, health reporters, hwmon sensor reads, firmware logs, ownership/heartbeat, EEPROM reads, and parts of MAC sync all depend on this transport working.
- Risks: completion matching is by message type, not request instance, so only one outstanding request per message class is supported and enforced. Mailbox readiness and BAR4 presence are critical; several paths degrade to `-ENODEV`. Ring ownership moves Rx buffers by recycling descriptor slots, so head/tail invariants must remain exact. Firmware capability parsing can disable Tx mailbox if management FW is below `MIN_FW_VER_CODE`.
- Study notes: start with mailbox ring lifecycle (`init`, `poll_tx_ready`, `poll`, `flush_tx`, `clean`), then read the parser table bottom-up to map each protocol. The log protocol supports batched history arrays, which is the most TLV-heavy parser here.
