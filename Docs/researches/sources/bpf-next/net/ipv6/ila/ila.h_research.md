# Research: sources/bpf-next/net/ipv6/ila/ila.h

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/ila/ila.h`
- Purpose: shared internal header for the ILA subsystem, defining address formats, per-net state, helper APIs, and cross-file declarations.
- Important symbols: `struct ila_locator`, `struct ila_identifier`, `struct ila_addr` model the split locator/identifier IPv6 address format; `CSUM_NEUTRAL_FLAG` and `compute_csum_diff8()` support checksum-neutral translation; `struct ila_params` carries rewrite parameters; `struct ila_net` stores per-net translation hash state.
- Dependencies: IPv6 address types, checksum helpers, generic netlink, lwtunnel-facing declarations, UAPI constants from `uapi/linux/ila.h`.
- Integration role: the type contract shared by control plane, lwtunnel path, and translation logic.
- Risks: `struct ila_identifier` uses endian-sensitive bitfields for `type` and `csum_neutral`; any reasoning about on-wire format must account for that explicitly.
- Study notes: understand `ila_addr` first: the destination IPv6 address is treated as `{ locator, identifier }`, and most later code mutates only the locator while preserving identifier semantics.
