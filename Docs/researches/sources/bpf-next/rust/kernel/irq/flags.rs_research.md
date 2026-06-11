# Research: sources/bpf-next/rust/kernel/irq/flags.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/irq/flags.rs`
- Purpose: typed wrapper for IRQ request flags used during handler registration.
- Important symbols: `Flags(c_ulong)` constants such as `TRIGGER_*`, `SHARED`, `ONESHOT`, `NO_SUSPEND`, `NO_THREAD`, `NO_AUTOEN`; bitwise ops and `into_inner`.
- Dependencies/integration: direct mapping to `IRQF_*` C constants from `bindings`, intended for the IRQ registration APIs reexported by `irq.rs`.
- Risks/study notes: combinations are validated by lower layers, not by this type; shared IRQ users must coordinate on sharing/trigger semantics, so type safety here is mostly representational rather than policy-enforcing.
