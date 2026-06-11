# Research: sources/bpf-next/net/ncsi/internal.h

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/internal.h`
- Purpose: private NCSI subsystem contract: enums, protocol/vendor constants, in-memory state structs, list macros, and internal function declarations.
- Important symbols: capability/mode enums; OEM IDs and payload offsets/lengths; state structs (`ncsi_channel`, `ncsi_package`, `ncsi_request`, `ncsi_dev_priv`); state-machine enums (`ncsi_dev_state_*`); iteration macros (`NCSI_FOR_EACH_*`); public-private helper prototypes.
- Dependencies/config: ties together Linux timers, workqueues, netlink (`nlmsghdr`, `genl_info`), list/RCU usage, and NCSI public `struct ncsi_dev`.
- Integration role: central shared schema for all `net/ncsi/*.c` files; most cross-file communication happens through these structs and enums.
- Risks: several structs contain lock-protected mutable arrays, raw bitmaps, and pointer-owned dynamic allocations (`addrs`, `vids`, skbs); correct lifetime and lock discipline are critical but not enforced here.
- Study notes: treat `ncsi_dev_priv` plus `ncsi_channel.state` as the key control-plane model; many functions mutate these fields indirectly through work/timer/response callbacks.
