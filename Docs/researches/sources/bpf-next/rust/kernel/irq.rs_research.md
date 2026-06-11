# Research: sources/bpf-next/rust/kernel/irq.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/irq.rs`
- Purpose: public IRQ abstraction entry point.
- Important symbols: submodules `flags` and `request`; reexports `Flags`, `Registration`, `ThreadedRegistration`, handler traits and return enums.
- Dependencies/integration: packages interrupt flag definitions with request/registration machinery from the unseen `request` module.
- Risks/study notes: only partial surface is visible here; actual request/handler semantics are outside this prompt.
