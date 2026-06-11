# Research: sources/bpf-next/include/linux/syscalls.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/syscalls.h`
- Purpose: the main non-arch syscall declaration header, plus macro machinery for defining syscalls and optionally attaching ftrace metadata.
- Important symbols/config: `SYSCALL_DEFINE{0..6}`, `__SYSCALL_DEFINEx`, argument-mapping macros, compat aliases, and massive syscall prototype lists. `CONFIG_ARCH_HAS_SYSCALL_WRAPPER` changes whether raw prototypes are emitted; `CONFIG_FTRACE_SYSCALLS` adds metadata/event objects.
- Dependencies/integration: pulls in many core kernel/UAPI headers and arch glue. It is the central declaration point for syscall entry points and `ksys_*` kernel-side equivalents/wrappers.
- Risks/study notes: this header mixes ABI declarations with macro metaprogramming; type-width rules are enforced via `__SC_TEST`, and alias-based wrappers sanitize syscall arguments. Any syscall addition/change here is ABI-significant and must respect ordering and compat behavior documented in comments.
