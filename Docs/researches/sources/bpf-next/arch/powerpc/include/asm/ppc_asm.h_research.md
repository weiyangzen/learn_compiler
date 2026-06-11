# Research: sources/bpf-next/arch/powerpc/include/asm/ppc_asm.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ppc_asm.h`
Purpose: large assembly support header for PowerPC kernel/low-level code, covering register save/restore macros, stack frame conventions, symbol declaration helpers, address loading, fixups, and assorted ISA/platform quirks.

Important symbols/configuration: `SAVE_GPRS`/`REST_GPRS`, FP/VR/VSR save macros, `SANITIZE_*` macros for interrupt register clearing, `_GLOBAL`/`_GLOBAL_TOC`, `LOAD_REG_*`, `PPC_CREATE_STACK_FRAME`, `MFTB/MFTBL`, `TLBSYNC`, `FIXUP_ENDIAN`, and register name aliases (`r0`..`r31`, `vs0`..`vs63`, etc.).

Dependencies: includes processor, firmware, feature-fixup, extable, and opcode headers; many paths split on `__powerpc64__`, ABI version, endianness, BookE/Book3S, sanitization, kprobes, and CPU errata configs.

Integration role: foundational macro layer used by most PowerPC assembly sources for portable stack layout, symbol ABI correctness, CPU-feature patching, and exception entry/exit mechanics.

Risks: correctness is highly config-sensitive; wrong macro choice can break ABI, TOC setup, endianness switching, or context save format. There is at least one typo in comments (“incdentially”), but more importantly some macros clobber LR or assume specific register availability.

Study notes: `FIXUP_ENDIAN` is a notable trampoline pattern using a endian-misread instruction stream; `SOFT_MASK_TABLE`/`RESTART_TABLE` emit linker-visible metadata sections from C/asm stringified contexts.
