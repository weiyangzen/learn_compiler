# Research: sources/bpf-next/arch/x86/include/asm/user.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/user.h`
Purpose: top-level exported user/core-dump register-state structures for x86, including extended xstate layout.

Important symbols/configuration: includes `user_32.h` or `user_64.h` for classic `struct user`, then defines `user_ymmh_regs`, `user_xstate_header`, and `user_xstateregs`. Comments describe how the structure matches XSAVE memory layout and how userspace should size it via `cpuid.(0xd,0).ebx`.

Dependencies/integration: used by ptrace, core dumps, and debuggers consuming `NT_X86_XSTATE`. It depends on architecture-specific register-layout headers and xstate hardware conventions.

Risks/study notes: this is highly ABI-sensitive; field order and size must match externally documented ptrace/core-note formats. The comments explicitly make userspace responsible for updating `header.xfeatures` when modifying state.
