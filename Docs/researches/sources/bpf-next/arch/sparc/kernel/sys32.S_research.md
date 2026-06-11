# Research: sources/bpf-next/arch/sparc/kernel/sys32.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sys32.S`
- Purpose: compat assembly shim for 32-bit `mmap2`, converting page-offset units before jumping to native `sys_mmap`.
- Important symbols: `sys32_mmap2`, `sys_mmap`, `sllx %o5, 12, %o5`.
- Dependencies: SPARC calling convention and the kernel’s expectation that `mmap2` offsets are 4 KiB based.
- Integration/risk/study: comment notes it uses `jmpl` rather than `call` to avoid return-stack side effects; this is ABI glue, not a full syscall implementation.
