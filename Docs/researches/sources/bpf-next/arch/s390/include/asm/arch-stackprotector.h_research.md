# Research: sources/bpf-next/arch/s390/include/asm/arch-stackprotector.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/arch-stackprotector.h`
Purpose/role: s390 arch wrapper for stack-protector setup and patch application. It exposes `__stack_chk_guard`, debug state, and thin `stack_protector_apply_early()` / `stack_protector_apply()` wrappers gated by `CONFIG_STACKPROTECTOR`.

Dependencies/integration: the real work is external; this header is the arch-facing call site used during early boot and later patching. Study note: the non-configured path is explicit and returns success without touching memory.
