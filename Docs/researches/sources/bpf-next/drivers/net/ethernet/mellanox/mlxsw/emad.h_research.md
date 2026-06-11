# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/emad.h

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/emad.h`
- Purpose: defines EMAD frame/TLV protocol constants used for in-band register and control messaging.
- Important symbols: max frame/retry limits (`MLXSW_EMAD_MAX_FRAME_LEN`, `MLXSW_EMAD_MAX_RETRY`), Ethernet header constants, TLV type enums, OP TLV class/method/status enums, and `mlxsw_emad_op_tlv_status_str()` for human-readable status text.
- Dependencies: standalone header with only scalar protocol definitions; no code generation macros or external structures beyond `u8`.
- Integration role: ABI/specification header for EMAD packet construction/parsing elsewhere in the driver stack.
- Risks: literal MAC addresses and ethertype are protocol constants, so changes here would be ABI-breaking. The status-to-string helper returns mutable `char *` even though it points to static strings.
- Study notes: OP TLV uses lengths in units of `u32`, not bytes. Status `MESSAGE_RECEIPT_ACK` explicitly implies retransmit behavior.
