# Research: sources/bpf-next/arch/powerpc/include/asm/syscalls.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/syscalls.h`
- Master declaration header for PowerPC-specific syscalls and syscall tables.
- It includes core syscall headers, defines endian-aware `merge_64()` for 32-bit long-long argument munging, declares many arch syscalls (`sys_rtas`, `sys_switch_endian`, `sys_swapcontext`, mmap variants, signal returns, subpage protection, PPC-specific pread/pwrite/readahead/truncate/fallocate variants), and under wrapper mode instead imports/generated syscall table declarations.
- Integration role is the contract between arch entry code, syscall tables, compat support, and the individual syscall implementations.
- Risks/study notes: many signatures intentionally expose split 64-bit arguments as separate register-sized pieces, especially on 32-bit and compat paths; auditing these helpers requires careful attention to endian-dependent `merge_64()` and wrapper-vs-non-wrapper build modes.
