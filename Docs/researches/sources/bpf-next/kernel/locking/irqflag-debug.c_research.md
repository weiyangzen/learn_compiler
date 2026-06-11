# Research: sources/bpf-next/kernel/locking/irqflag-debug.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/locking/irqflag-debug.c`
- Purpose/integration: tiny debug helper warning on invalid `raw_local_irq_restore()` usage.
- Key symbols/deps: `warn_bogus_irq_restore()` is `noinstr`, brackets `WARN_ONCE()` with `instrumentation_begin/end()`, and is exported.
- Risks/study notes: instrumentation suppression is the main point; this code must be callable from fragile IRQ/trace contexts.
