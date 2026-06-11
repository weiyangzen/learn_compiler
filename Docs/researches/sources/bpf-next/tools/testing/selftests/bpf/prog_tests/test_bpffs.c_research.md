# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpffs.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpffs.c`
- Purpose: filesystem-behavior test for bpffs mounts, iterator debug files, and `renameat2()` semantics across directories and pinned BPF objects.
- Important symbols/config: child process `fn()` unshares mount namespace, mounts tmpfs then two bpffs instances under `TDIR`, reads `maps.debug`/`progs.debug` looking for `"iter"`, creates directories and pins an array map at `/fs1/c`, then tests `RENAME_EXCHANGE` and `RENAME_NOREPLACE`.
- Dependencies: mount namespace operations, bpffs support, `bpf_map_create`, `bpf_obj_pin`, filesystem syscalls.
- Integration role: validates bpffs VFS behavior rather than program execution, especially mixed-object rename semantics and visibility of iterator-backed debug files across multiple mounts.
- Risks: requires mount privileges; cleanup is manual and child-process-based, so stale mounts/directories are possible on abnormal failure.
- Study notes: `read_iter()` is a simple sanity check that bpffs debug iterator files are readable; the rename tests are the real ABI focus.
