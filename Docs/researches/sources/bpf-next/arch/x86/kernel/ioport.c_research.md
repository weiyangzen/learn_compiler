# Research: sources/bpf-next/arch/x86/kernel/ioport.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/ioport.c`
- Purpose: implementation of x86 `ioperm()` and `iopl()` semantics via per-thread I/O permission bitmaps and TSS bitmap updates.
- Important state: shared `struct io_bitmap` objects with refcount/sequence/max, `thread.io_bitmap`, `thread.iopl_emul`, and global `io_bitmap_sequence`.
- Sharing/update model: `io_bitmap_share()` lets forked tasks share an immutable bitmap copy-on-write style; `ksys_ioperm()` duplicates when refcounted, edits permission bits, updates max used span, and bumps a sequence so return-to-user reload logic updates the TSS bitmap.
- `iopl()` behavior: emulates privilege level 3 as “all ports enabled” without using CPU IOPL, specifically to avoid granting user-space `CLI/STI`; levels 0-2 collapse to disabled access.
- Security/config gating: both syscalls require `CAP_SYS_RAWIO` for privilege gain and respect lockdown; if `CONFIG_X86_IOPL_IOPERM` is off they return `-ENOSYS`.
- Study note: task-local bitmap state and actual TSS state are intentionally decoupled and synchronized lazily on user return.
