# Research: sources/bpf-next/arch/loongarch/include/asm/uaccess.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/uaccess.h`
- Purpose/keys: full user access layer implementing `get_user/put_user`, raw inline asm load/store sequences, exception-table fixups, `__copy_user`, `clear_user`, string helpers, and nofault kernel access wrappers.
- Deps/role: central to syscall argument copying, ptrace, signal, and general user/kernel boundary handling; depends on extable support, `access_ok()`, and LoongArch load/store instructions.
- Risks/notes: fault-fixup paths are architecture-critical; 32-bit 64-bit-value access splits into two word accesses and must keep zero-on-fault semantics. `__get_kernel_nofault/__put_kernel_nofault` also log exception code and caller on failure, which is useful for study/debug.
