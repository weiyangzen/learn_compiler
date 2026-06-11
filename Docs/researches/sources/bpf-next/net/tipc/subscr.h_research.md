# Research: sources/bpf-next/net/tipc/subscr.h

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/subscr.h`
Declares the subscription object layout and the API used by the topology service and name table. The most important ABI-relevant pieces are `struct tipc_subscription` and the `tipc_sub_read`, `tipc_sub_write`, and `tipc_evt_write` macros, which encode legacy host/user endianness detection from `filter` bits.

Integration is with `topsrv.h`, name-table subscription lists, and per-net topology server init/exit hooks. Main risk is that the byte-swap convention is implicit and fragile: any caller mis-setting `filter` can corrupt interpreted ranges, timeout, or event payload fields.
