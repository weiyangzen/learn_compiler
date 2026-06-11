# Research: sources/bpf-next/arch/x86/kernel/traps.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/traps.c`
- Purpose: main x86 trap/exception handling implementation covering #DE/#UD/#GP/#DB/#DF/#NM/#XF/#VE and related warning/BUG decoding paths.
- Important symbols/config: `decode_bug()`, `handle_bug()`, `do_trap*()`, `exc_general_protection`, `exc_invalid_op`, `exc_debug_*`, `math_error()`, `trap_init()`; many config-dependent paths for `CONFIG_X86_64`, `CONFIG_VMAP_STACK`, `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_INTEL_TDX_GUEST`, `CONFIG_X86_FRED`, `CONFIG_X86_ESPFIX64`.
- Dependencies: IDT/FRED entry macros, notifier chains, kprobes/kgdb/uprobes, FPU/xstate, SEV-ES VC init, VDSO/vsyscall/vm86 helpers, insn decoder, text patching/static call warning encodings.
- Integration role: central architecture exception dispatch and diagnostic layer, connecting low-level CPU faults to fixups, signals, warnings, oopses, and virtualization-specific recovery.
- Risks/study notes: this file is full of correctness-sensitive entry-context distinctions; `decode_bug()` is tightly coupled to binary instruction encodings from other subsystems; #GP/#DB/#DF paths contain compatibility and exploit-mitigation logic; TDX/SEV/FRED paths add additional entry assumptions that future entry-code changes must preserve.
