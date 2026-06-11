# Research: sources/bpf-next/arch/s390/mm/extable.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/extable.c`
- Purpose: s390 exception-table lookup and fixup dispatch for kernel faults, unaligned/user-access recovery, zeropad loads, FPC reset, BPF probe exceptions, and `mvcos` retry handling.
- Important symbols: `s390_search_extables()` searches normal and `amode31` extables; `fixup_exception()` switches on `ex->type`; handlers mutate `regs->psw.addr` and selected GPRs using `FIELD_GET()` over encoded `ex->data`.
- Dependencies/config: depends on generic extable helpers plus s390-specific exception encoding (`asm-extable.h`, `asm/extable.h`) and FPU helper `fpu_sfpc()`.
- Integration role: central recovery path used by page fault and probe machinery; BPF JIT emits `EX_TYPE_BPF` entries consumed here.
- Risks: `ex_handler_zeropad()` dereferences aligned kernel memory derived from fault address; correctness depends on extable emitter guaranteeing safe conditions. `panic("invalid exception table entry")` makes unknown types fatal.
- Study notes: `ex_handler_ua_mvcos()` rewrites the retry length rather than branching elsewhere; the fixup lands on the instruction itself and forces a zero-cc completion path.
