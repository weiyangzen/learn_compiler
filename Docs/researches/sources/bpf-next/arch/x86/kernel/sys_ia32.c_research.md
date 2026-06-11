# Research: sources/bpf-next/arch/x86/kernel/sys_ia32.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/sys_ia32.c`
- Purpose: IA32/compat syscall wrappers on x86-64 for 32-bit argument layouts and structure translation.
- Important symbols/config: 64-bit offset wrappers (`ia32_truncate64`, `ia32_pread64`, etc.), compat stat translators (`cp_stat64()` and `ia32_*stat64`), `ia32_mmap`, `ia32_clone`; many are under `CONFIG_IA32_EMULATION`.
- Dependencies: generic `ksys_*` helpers, VFS stat APIs, compat syscall macros, user access helpers, `kernel_clone()`.
- Integration role: preserves 32-bit userspace ABI on x86-64 by widening split arguments and translating compat structs.
- Risks/study notes: endian assumption is explicit for split low/high argument packing; `cp_stat64()` is ABI-critical and manually writes every field; `ia32_mmap` validates page alignment of `offset`.
