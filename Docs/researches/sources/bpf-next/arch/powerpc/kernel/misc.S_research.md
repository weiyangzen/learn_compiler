# Research: sources/bpf-next/arch/powerpc/kernel/misc.S

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/misc.S`
Purpose: small low-level assembly helpers shared across PPC32/64, including relocation offset discovery, `setjmp`/`longjmp`, and current stack-frame retrieval.

Important symbols/configuration: `reloc_offset` / `add_reloc_offset` compute runtime-vs-link-time delta before full mapping; `setjmp` and `longjmp` save/restore LR, SP, TOC, CR, and nonvolatile GPRs with PPC32/PPC64 differences; `current_stack_frame` exports the caller’s frame pointer slot.

Dependencies/integration: depends on ABI-specific register-save conventions and assembler macros like `PPC_STL/PPC_LL`.

Risks: these routines are ABI-sensitive and intentionally minimal; incorrect save layout would corrupt control flow globally.

Study notes: useful mostly for early boot relocation and nonlocal jump implementation details.
