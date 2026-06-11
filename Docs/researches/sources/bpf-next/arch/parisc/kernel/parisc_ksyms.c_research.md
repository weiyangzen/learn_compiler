# Research: sources/bpf-next/arch/parisc/kernel/parisc_ksyms.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/parisc_ksyms.c`
- Purpose: exports PA-RISC-specific symbols so loadable modules can link against arch helpers, compiler runtime routines, tracing hooks, and page primitives.
- Important symbols/configuration: exports atomic helpers (`__xchg*`, `__cmpxchg*`, `__atomic_hash` on SMP), user helper `lclear_user`, 32-bit-only `$global$` and `$$dyncall`, libgcc-style helpers (`__ashrdi3`, `__muldi3`, `__ucmpdi2`, 64-bit divide/mod helpers under `CONFIG_64BIT`), function pointer canonicalizer, `_mcount` under `CONFIG_FUNCTION_TRACER`, and `clear_page_asm` / `copy_page_asm`.
- Dependencies: standard module export machinery, arch atomic/uaccess/io headers, and externally defined assembly/compiler helper symbols.
- Integration role: provides the ABI surface between core arch code and modules. Without these exports, PA-RISC modules would fail to resolve compiler-emitted helper calls or architecture-specific primitives.
- Risks: symbol set is configuration-sensitive; module compatibility depends on exact exported helper names, including unusual PA-RISC symbols like `$$divU_10` and `$global$`.
- Study notes: this file is mostly an inventory. The interesting part is what it reveals about PA-RISC module/runtime needs: custom arithmetic helpers, special function pointer comparison logic, and assembly page primitives.
