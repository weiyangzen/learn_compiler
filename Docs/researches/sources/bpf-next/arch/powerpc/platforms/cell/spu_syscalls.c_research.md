# Research: sources/bpf-next/arch/powerpc/platforms/cell/spu_syscalls.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spu_syscalls.c`
- Purpose: kernel syscall stubs and module-registration glue that let userspace create/run SPU contexts through an implementation supplied by `spufs`.
- Important symbols: RCU-protected `spufs_calls`; `SYSCALL_DEFINE4(spu_create)`; `SYSCALL_DEFINE3(spu_run)`; `register_spu_syscalls()` / `unregister_spu_syscalls()`; coredump forwarding helpers.
- Dependencies/config: under `CONFIG_SPU_FS_MODULE`, it pins the owning module with `try_module_get`; otherwise direct pointer access is used. Depends on `struct spufs_calls` ABI from visible headers.
- Integration role: decouples the syscall ABI from filesystem/module linkage. `spufs` registers its callbacks during module init.
- Risks: registration is singleton and unsynchronized except via simple pointer checks/RCU; `BUG_ON` in unregister path assumes owner identity matches.
- Study notes: useful for understanding how the SPU feature stays callable whether `spufs` is built-in or modular.
