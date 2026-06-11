# Research: sources/bpf-next/drivers/net/vmxnet3/upt1_defs.h

Source group: `group-002714-58097b6362e6`
Grouped report: `Docs/researches/groups/group-002714-58097b6362e6_research.md`

## `sources/bpf-next/drivers/net/vmxnet3/upt1_defs.h`
Purpose: defines the UPT1 shared ABI pieces used by vmxnet3 for stats, RSS configuration, interrupt moderation levels, and advertised feature bits.

Important symbols/configuration:
- Stats structs: `UPT1_TxStats`, `UPT1_RxStats` are device/queue-visible counters with separate unicast/multicast/broadcast/LRO/TSO accounting.
- RSS ABI: `UPT1_RSSConf`, `UPT1_RSS_HASH_TYPE_*`, `UPT1_RSS_HASH_FUNC_*`, plus fixed limits `UPT1_RSS_MAX_KEY_SIZE` and `UPT1_RSS_MAX_IND_TABLE_SIZE`.
- Interrupt moderation levels: `UPT1_IML_*`, including `UPT1_IML_ADAPTIVE`.
- Feature flags enum: `UPT1_F_RXCSUM`, `UPT1_F_RSS`, `UPT1_F_RXVLAN`, `UPT1_F_LRO`, `UPT1_F_RXINNEROFLD`.

Dependencies:
- Consumed by `vmxnet3_defs.h` via direct include.
- Uses little-endian feature constants via `cpu_to_le64(...)`, so callers must treat these as wire/shared-memory values, not plain host-endian bit indices.

Integration role:
- Serves as the low-level contract between Linux driver and VMware device/firmware for common offload and RSS capabilities.
- Queue descriptors in `vmxnet3_defs.h` embed `UPT1_TxStats` and `UPT1_RxStats`, so these layouts are part of the stable shared-memory ABI.

Risks:
- Endianness matters: the feature enum values are already converted to little-endian constants.
- Fixed-size RSS key/indirection arrays mean callers must clamp inputs to device-defined maxima.

Study notes:
- Treat this file as ABI, not policy: it defines formats and constants, while higher-level behavior is likely implemented elsewhere.
- The split between `UPT1_*` and `Vmxnet3_*` suggests UPT is a more generic paravirtual transport layer and vmxnet3 adds device-specific control/descriptor structures.
