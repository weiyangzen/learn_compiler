# Research: sources/bpf-next/arch/riscv/kernel/sys_riscv.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/sys_riscv.c`
Contains RISC-V-specific syscalls: `mmap`/`mmap2` wrappers, instruction-cache flush, and the default not-implemented syscall target. `riscv_sys_mmap()` validates sub-page offsets and forces `PROT_READ` when `PROT_WRITE` is set without it, to avoid selecting shadow-stack-only protection encodings from `protection_map[VM_WRITE]`.

`riscv_flush_icache` validates flags against `SYS_RISCV_FLUSH_ICACHE_ALL` and delegates to `flush_icache_mm()`, with a local/all-threads choice. Integration role is arch syscall ABI support, with `__riscv_sys_ni_syscall()` filling the syscall table default. Risk is subtle ABI policy in the mmap wrapper; userspace-visible permissions are adjusted here.
