# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/libertas_tf.h

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/libertas_tf.h`
- Purpose: central ABI/header for the thinfirm `libertas_tf` driver. It defines firmware command IDs, radio/MAC constants, packed wire structs, driver-private state, and the command submission API shared across the implementation.
- Important symbols/config: `CMD_*` firmware opcodes, `CMD_RET()`, radio/preamble flags, region codes, `enum lbtf_mode`, `enum mv_ms_type`, buffer sizes like `LBS_UPLD_SIZE`, `MRVL_MAX_BCN_SIZE`, `MRVDRV_ETH_{TX,RX}_PACKET_BUFFER_SIZE`.
- Data layout is firmware-facing: `struct txpd`, `rxpd`, `cmd_header`, and all `cmd_ds_*` payloads are `__packed` and little-endian typed, so field order and sizes are ABI-sensitive.
- `struct lbtf_private` is the core runtime object: mac80211 handle, hardware ops, command queues, retry timer, multicast state, channel/rate tables, beacon PS queue, and tx/rx temporary skb state.
- Dependencies: Linux kernel locking/timer/workqueue primitives, mac80211 types, and a platform-specific `lbtf_ops` transport layer with `hw_host_to_card`, firmware programming, and reset hooks.
- Integration role: this header is the contract between the generic thinfirm logic and bus-specific code, and between driver code and the firmware command protocol.
- Risks/study notes: the `lbtf_cmd()` macro temporarily overwrites `hdr.size` to `sizeof(*cmd)` while preserving caller-provided copyback size via `__sz`; this is subtle and important for response handling. Any change to packed structs or endian annotations is firmware ABI breaking.
