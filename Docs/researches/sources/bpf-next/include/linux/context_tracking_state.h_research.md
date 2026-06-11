# Research: sources/bpf-next/include/linux/context_tracking_state.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/context_tracking_state.h`
Purpose: defines the context-tracking state model, packed state-bit layout, per-CPU storage, and state-query helpers.

- Important symbols: `enum ctx_state`, `struct context_tracking`, bitfield layout macros (`CT_STATE_*`, `CT_RCU_WATCHING_*`, masks), per-CPU `context_tracking`, and helpers like `__ct_state()`, `ct_rcu_watching*()`, `ct_nesting*()`, `context_tracking_enabled*()`, `ct_state()`.
- Configuration: pieces are gated separately by `CONFIG_CONTEXT_TRACKING`, `CONFIG_CONTEXT_TRACKING_USER`, `CONFIG_CONTEXT_TRACKING_IDLE`, `CONFIG_RCU_DYNTICKS_TORTURE`.
- Dependencies: percpu, static keys, and the IRQ header.
- Integration role: backing storage and bit encoding consumed by the higher-level context-tracking APIs.
- Risks: the single atomic packs both context state and RCU-watching counter bits; this layout is compact but easy to misuse. Width macros depend on `bits_per()` and available atomic width.
- Study notes: the comment diagram explaining the packed atomic layout is the key to reading the helpers correctly.
