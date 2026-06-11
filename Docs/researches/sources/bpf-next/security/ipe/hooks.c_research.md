# Research: sources/bpf-next/security/ipe/hooks.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/hooks.c`
- Purpose: concrete LSM hook implementations and integrity-blob mutation hooks for IPE.
- Important symbols: execution-path hooks `ipe_bprm_check_security()`, `ipe_bprm_creds_for_exec()`, `ipe_mmap_file()`, `ipe_file_mprotect()`; kernel object hooks `ipe_kernel_read_file()`, `ipe_kernel_load_data()`, `ipe_unpack_initramfs()`; optional blob mutators `ipe_bdev_setintegrity()`, `ipe_bdev_free_security()`, `ipe_inode_setintegrity()`.
- Dependencies/config: depends on VFS, LSM hook enums, dm-verity digest type, fs-verity, and IPE eval/digest helpers.
- Integration role: translates kernel events and integrity callbacks into `ipe_eval_ctx` plus persistent blob state.
- Risks/study notes: kernel read/load enum mappings must stay synchronized with policy op names; unknown enum values emit `WARN()` and fall back to `IPE_OP_INVALID`, which then uses defaults in the evaluator.
