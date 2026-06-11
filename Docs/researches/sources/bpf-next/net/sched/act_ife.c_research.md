# Research: sources/bpf-next/net/sched/act_ife.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_ife.c`
- Purpose: Inter-FE action that encodes metadata into packets or decodes metadata from packets, plus a registry for pluggable metadata operators.
- Important symbols: exported metadata helpers such as `ife_encode_meta_u16/u32()`, `ife_get_meta_u16/u32()`, `ife_alloc_meta_u16/u32()`; registry functions `register_ife_op()` / `unregister_ife_op()` and lookup `find_ife_oplist()`; action paths `tcf_ife_encode()`, `tcf_ife_decode()`, and `tcf_ife_init()`.
- Dependencies/configuration: `net/ife.h`, metadata operator modules, tc action core, Ethernet header manipulation, optional module autoload for metadata decoders/encoders.
- Integration role: acts as a metadata transport mechanism inside tc pipelines, with per-action lists of metadata items or “use all known metadata” fallback.
- Risks: encode path is MTU-sensitive and drops on malformed/failed encode; decode path treats unknown metadata IDs as overlimit-style events rather than hard failure; metadata operator lifetime depends on module refs and RCU cleanup; the `EXPORT_SYMBOL_GPL()` lines around register/unregister deserve a careful read because their pairing is visually surprising.
- Study notes: this file is both a framework and an action. Separate “metadata-op registry mechanics” from “packet encode/decode path” when studying it.
