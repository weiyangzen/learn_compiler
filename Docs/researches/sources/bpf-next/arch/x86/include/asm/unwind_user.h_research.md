# Research: sources/bpf-next/arch/x86/include/asm/unwind_user.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/unwind_user.h`
Purpose: user-space stack-unwind helpers and initial frame templates for x86.

Important symbols/configuration: under `CONFIG_UNWIND_USER`, `unwind_user_word_size()` returns `0` for VM86, else `8` or `4` based on `user_64bit_mode(regs)`. Under `CONFIG_HAVE_UNWIND_USER_FP`, `ARCH_INIT_USER_FP_FRAME` and `ARCH_INIT_USER_FP_ENTRY_FRAME` provide frame-layout initializers, and `unwind_user_at_function_start()` delegates to `is_uprobe_at_func_entry()`.

Dependencies/integration: depends on `pt_regs` and uprobe support. It is a bridge between generic user unwinding and x86-specific calling/frame conventions.

Risks/study notes: VM86 is explicitly unsupported for unwinding. The macro initializers are layout-sensitive and effectively part of the unwind ABI for frame-pointer-based user unwinding.
