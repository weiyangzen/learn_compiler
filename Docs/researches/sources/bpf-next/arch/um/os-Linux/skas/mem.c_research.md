# Research: sources/bpf-next/arch/um/os-Linux/skas/mem.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/skas/mem.c`
Purpose: queue, batch, and flush stub-side mmap/munmap requests into a child’s shared `stub_data`. Important symbols: `syscall_stub_dump_error()`, `syscall_stub_flush()`, `syscall_stub_alloc()`, `map()`, `unmap()`, `get_stub_fd()`, `do_syscall_stub()`, `init_syscall_regs()`. Dependencies: `struct stub_data`/`stub_syscall`, ptrace register injection in ptrace mode, seccomp wait/FD-passing path, `phys_mapping()`, and embedded `__syscall_stub_start`. Integration role: this is the host-side producer for the stub syscall queue consumed by `kernel/skas/stub.c`. Risks/study notes: batching/compression of adjacent mmaps/unmaps is correctness-sensitive; seccomp FD-slot mapping must stay consistent with `STUB_MAX_FDS` and queue flush boundaries.
