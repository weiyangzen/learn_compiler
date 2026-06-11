# Research: sources/bpf-next/include/linux/ucopysize.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/ucopysize.h`
- Purpose: copy-size and object-size hardening helpers used by `uaccess.h` and `uio.h`.
- Important symbols/configuration: `check_object_size()`, compile-time overflow sentinels `__bad_copy_from()` / `__bad_copy_to()`, runtime `copy_overflow()`, and `check_copy_size()`.
- Dependencies: BUG/WARN helpers, optional hardened usercopy static key under `CONFIG_HARDENED_USERCOPY`.
- Integration role: common enforcement layer that combines compiler object-size knowledge, runtime validation, and bug/warn policy before usercopy operations proceed.
- Risks: object-size knowledge is only as good as compiler visibility; constant and non-constant length cases diverge in behavior; overlarge `bytes > INT_MAX` is warned and rejected.
- Study notes: `check_copy_size()` is the main gate used by higher-level copy helpers.
