# Research: sources/bpf-next/arch/s390/mm/physaddr.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/physaddr.c`
- Purpose: arch-specific `__phys_addr()` implementation with vmalloc/module sanity checks and optional 31-bit address-range validation.
- Important symbols: single exported `__phys_addr(unsigned long x, bool is_31bit)`.
- Dependencies/config: generic page translation and `VIRTUAL_BUG_ON`.
- Integration role: low-level helper used where callers need checked physical-address conversion.
- Risks: intentionally BUGs on vmalloc/module addresses or 31-bit overflow instead of returning an error.
- Study notes: thin wrapper over `__pa_nodebug()`; all policy is in the guard checks.
