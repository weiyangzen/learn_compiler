# Research: sources/bpf-next/io_uring/register.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/register.c`
- Purpose: implements the `io_uring_register` syscall dispatcher and many registration sub-operations.
- Important symbols: `io_probe()`, personality register/unregister, restriction parsing (`io_parse_restrictions`, `io_register_restrictions*`), iowq affinity/worker limit registration, clock registration, ring resize (`io_register_resize_rings()`), memory region registration, `__io_uring_register()`, `io_uring_register_blind()`, syscall entrypoint.
- Dependencies/integration: central fan-out to files/buffers/resource registration (`rsrc.c`), SQPOLL (`sqpoll.c`), task context/ring-fd registration (`tctx.c`), query/zcrx/BPF filter subsystems, and region/mmap code.
- Risks/study notes: this file mixes pure metadata ops with heavyweight state changes; ring resize is especially delicate because it swaps mmap-visible shared memory under locks and RCU; restrictions have both per-ring and per-task blind registration paths with capability/no_new_privs checks.
