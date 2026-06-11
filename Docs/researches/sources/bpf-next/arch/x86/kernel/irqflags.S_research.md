# Research: sources/bpf-next/arch/x86/kernel/irqflags.S

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/irqflags.S`
- Purpose: minimal assembly implementation of `native_save_fl()`.
- Behavior: in `.noinstr.text`, executes `pushf`/`pop` into the return register and returns; exported for C users.
- Integration role: low-level helper for reading native interrupt flags without compiler instrumentation noise.
- Study note: placement in `noinstr` is the main detail here.
