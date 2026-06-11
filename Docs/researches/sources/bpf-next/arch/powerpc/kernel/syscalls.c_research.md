# Research: sources/bpf-next/arch/powerpc/kernel/syscalls.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/syscalls.c`
- Purpose: miscellaneous PowerPC-specific syscalls and wrappers with nonstandard ABI or arch behavior.
- Important symbols/config: `do_mmap2()`, `SYSCALL_DEFINE6(mmap2)`, compat `mmap2`, `SYSCALL_DEFINE6(mmap)`, `ppc64_personality`, `ppc_fadvise64_64`, `switch_endian`.
- Dependencies: `arch_validate_prot()`, `ksys_mmap_pgoff()`, `ksys_personality()`, current thread regs/flags.
- Integration role: supplements generic syscalls with PPC ABI rules such as page-shifted offsets for `mmap2`, Linux32 personality preservation on PPC64, and runtime endian switching.
- Risks: `switch_endian` toggles `MSR_LE` and forces `_TIF_RESTOREALL`; incorrect return-path handling would corrupt userspace state. `do_mmap2()` enforces alignment based on shift, which is ABI-visible.
- Study notes: `ppc64_personality` intentionally maps `PER_LINUX32` results back to a 64-bit visible `PER_LINUX` personality encoding for compat behavior.
