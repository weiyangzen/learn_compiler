# Research: sources/bpf-next/arch/arm/include/asm/current.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/current.h`
Purpose: defines how `current` is retrieved on ARM. Key logic is `get_current()`, which can use `__builtin_thread_pointer()`, TPIDRURO reads, the `__current` symbol, or SMP alternative patching via `LOAD_SYM_ARMV6`, depending on config and ISA. Depends on `asm/insn.h`, TPIDRURO support, SMP alternatives, and `CONFIG_CURRENT_POINTER_IN_TPIDRURO`; this is a hot-path task lookup primitive. Risks/study: codegen is highly config-sensitive, and the v6/SMP alt path is subtle because it mixes fallback globals with runtime patching.
