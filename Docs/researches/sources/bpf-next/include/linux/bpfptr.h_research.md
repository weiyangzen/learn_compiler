# Research: sources/bpf-next/include/linux/bpfptr.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpfptr.h`
- Purpose: lightweight abstraction for pointers that may reference kernel or user memory, implemented as an alias of `sockptr_t`.
- Important symbols:
  - Constructors/checks: `bpfptr_is_kernel()`, `KERNEL_BPFPTR()`, `USER_BPFPTR()`, `make_bpfptr()`, `bpfptr_is_null()`.
  - Mutation/copy helpers: `bpfptr_add()`, `copy_from_bpfptr_offset()`, `copy_from_bpfptr()`, `copy_to_bpfptr_offset()`.
  - Allocation/string helpers: `kvmemdup_bpfptr_noprof()`/`kvmemdup_bpfptr()`, `strncpy_from_bpfptr()`.
- Dependencies: `linux/mm.h`, `linux/sockptr.h`, user-copy and kernel-nofault copy helpers, `kvmalloc`.
- Integration role: unifies syscall/kernel helper code that must accept either user or kernel pointers without duplicating branches.
- Risks:
  - Kernel-pointer reads use `copy_from_kernel_nofault`, so callers must still handle partial/failed copies.
  - Pointer arithmetic via `bpfptr_add()` assumes the wrapped pointer is valid and suitably typed.
- Study notes: this is a thin convenience layer; most semantics come directly from `sockptr_t` and copy helpers.
