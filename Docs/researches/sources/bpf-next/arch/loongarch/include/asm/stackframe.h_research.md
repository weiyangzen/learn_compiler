# Research: sources/bpf-next/arch/loongarch/include/asm/stackframe.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/stackframe.h`
- Purpose/keys: major asm macro library for exception/syscall frame save-restore, DMW setup, mode setup, stack switching, unwind CFI hints, and `STACKLEAK_ERASE`.
- Deps/role: consumed by entry/trap asm and tied to generated offsets, CSR definitions, thread-info layout, and ORC/CFI metadata.
- Risks/notes: this is one of the most ABI-critical files; save/restore order, user-vs-kernel stack switching, and `u0/tp` handling must match `pt_regs` layout exactly.
