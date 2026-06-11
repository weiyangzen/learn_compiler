# Research: sources/bpf-next/net/bluetooth/bnep/bnep.h

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/bnep/bnep.h`
- Purpose: Shared protocol definitions, ioctl ABI, session struct, and internal helper declarations for BNEP.
- Important symbols: packet/control constants, `struct bnep_session`, ioctl request structs (`bnep_connadd_req`, `bnep_conninfo`, etc.), `bnep_mc_hash()`.
- Dependencies: Bluetooth core types, CRC32, Ethernet constants.
- Integration role: Defines both kernel-internal contracts across BNEP source files and user-visible ioctl layouts.
- Risks: Ioctl structs are ABI-sensitive. `struct bnep_session` mixes network/device/socket/task state and is used as `netdev_priv`, so layout stability matters across BNEP source files.
- Study notes: The protocol supports control extension frames, compressed Ethernet headers, and optional multicast/protocol filtering negotiated over control messages.
