# Research: sources/bpf-next/lib/test_fpu_glue.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fpu_glue.c`
- Purpose: debugfs-facing kernel module that brackets `test_fpu()` with `kernel_fpu_begin()/end()` and exposes it as a read-only selftest.
- Important symbols: `test_fpu_get()`, `DEFINE_DEBUGFS_ATTRIBUTE(test_fpu_fops, ...)`, `selftest_dir`, `test_fpu_init()`, `test_fpu_exit()`.
- Dependencies/config: `debugfs`, `linux/fpu.h`, `kernel_fpu_available()`, imported `test_fpu()`.
- Integration role: runtime harness validating that kernel FPU state management survives userland-modified FP control state.
- Risks/study notes: `debugfs_create_file_unsafe()` is acceptable here because this is a test helper; the read returns `"1\n"` even though status comes from the function return code.
