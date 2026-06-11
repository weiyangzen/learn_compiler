# Research: sources/bpf-next/arch/x86/include/asm/alternative.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/alternative.h`
- Purpose: core x86 alternative-instruction framework for runtime patching based on CPU features, including C and assembly interfaces.
- Important symbols/config: `struct alt_instr`, `ALTERNATIVE*` macros, `LOCK_PREFIX`, `alternative_call*`, retpoline/return/call-thunk hooks, SMP alternative support, and assembler-side `altinstr_entry`/`__ALTERNATIVE`.
- Dependencies/integration: used pervasively across x86 for CPU-feature patching, SMP lock elision, call thunking, IBT/FineIBT/rethunk, and module text patching.
- Risks/study notes: this is infrastructure-heavy and layout-sensitive. The `ft_flags` packing combines CPUID bits with patch flags. Text-section bookkeeping, replacement lengths, and special sections (`.altinstructions`, `.altinstr_replacement`, `.smp_locks`) are critical to understand before modifying.
