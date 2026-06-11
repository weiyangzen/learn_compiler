# Research: sources/bpf-next/include/linux/memfd.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memfd.h`
Declares the memfd internals exposed to the rest of the kernel: `memfd_fcntl()`, `memfd_alloc_folio()`, mmap seal checking, file allocation, and seal get/add helpers. `MEMFD_ANON_NAME` is the default synthetic name.
Behavior is gated by `CONFIG_MEMFD_CREATE`; otherwise everything degrades to `-EINVAL` or harmless no-op success for mmap seal checking. Integration role is internal VM/VFS support; risk is callers assuming memfd support exists unconditionally or misunderstanding sealing checks as purely metadata rather than access-control enforcement.
