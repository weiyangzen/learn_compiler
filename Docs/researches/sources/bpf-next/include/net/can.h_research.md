# Research: sources/bpf-next/include/net/can.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/can.h`
Purpose: defines CAN-specific skb extension payload carried alongside generic socket buffers.

Important symbols/configuration: `struct can_skb_ext` with `can_iif`, `can_framelen`, `can_gw_hops`, and `can_ext_flags`. The comment documents each field’s meaning, especially echo frame length caching and gateway TTL-like hop tracking.

Dependencies: none visible beyond primitive integer types and whatever skb extension mechanism includes this header elsewhere.

Integration role: compact metadata carrier for CAN stack paths that need per-skb auxiliary state not stored in the base skb.

Risks: very ABI/structure-layout sensitive if embedded in generic skb extension handling. Field semantics are compact and easy to misuse, especially `can_framelen` as cached length and `can_gw_hops` as mutable forwarding counter.

Study notes: this is a pure data definition. The 2026 copyright suggests recent or refreshed code, so nearby users likely reveal newer CAN skb-extension patterns.
