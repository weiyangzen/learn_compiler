# Research: sources/bpf-next/drivers/net/dsa/b53/b53_priv.h

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_priv.h`
- Purpose: private B53 shared header defining transport ops, device state, ARL entry encoding helpers, chip/variant predicates, and exported core APIs.
- Important symbols: `struct b53_io_ops`, `struct b53_device`, `struct b53_port`, `struct b53_vlan`, `struct b53_arl_ops`, and chip ID constants. The `b53_build_op` macro generates mutex-protected typed register wrappers around backend ops.
- Dependencies/integration: this is the contract between `b53_common.c` and all transport drivers. It also exposes shared helpers for SerDes, reset GPIO lookup, and exported DSA feature hooks.
- Risks/study notes: `is5365()` is compile-time gated by `CONFIG_BCM47XX`, which means some chip-family behavior disappears outside that config. The ARL conversion helpers encode multiple chip-specific layouts; bugs here would corrupt FDB/MDB behavior across all backends.
