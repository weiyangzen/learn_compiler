# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/syscalls.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/syscalls.c`
Purpose: implements the `spufs` syscall callbacks for creating an SPU context file and running an SPU from user space.

Important symbols/configuration: `do_spu_run()` validates the file against `spufs_context_fops`, copies in/out `npc` and `status`, and delegates to `spufs_run_spu()`. `do_spu_create()` uses VFS path creation helpers and calls `spufs_create()`. These are published through global `struct spufs_calls spufs_calls`.

Dependencies: `spufs.h`, VFS/mount/namei helpers, `uaccess`, and optional coredump hooks under `CONFIG_COREDUMP`.

Integration role: this is the narrow syscall-to-filesystem bridge that lets generic kernel syscall plumbing call into `spufs` operations.

Risks: thin wrapper only; main correctness hinges on downstream `spufs_*` helpers. `do_spu_run()` does partial result propagation even if later `put_user()` fails.

Study notes: useful as the entry layer when tracing user-visible SPU lifecycle: create via `spu_create`, then run via `spu_run`, with `struct spufs_calls` serving as the ABI handoff point.
