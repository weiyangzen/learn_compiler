# Research: sources/bpf-next/drivers/platform/x86/intel/ifs/sysfs.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ifs/sysfs.c`
- Purpose: serializes user-triggered IFS actions and exposes test state via sysfs.
- Important symbols: semaphore `ifs_sem`; attributes `details`, `status`, `run_test`, `current_batch`, `image_version`; exported attribute arrays `plat_ifs_attrs` / `plat_ifs_array_attrs`.
- Dependencies/integration: calls `do_core_test()` and `ifs_load_firmware()` from sysfs stores.
- Risks/study notes: the semaphore is the only visible cross-file guard against running tests while reloading firmware; array-BIST devices intentionally omit batch/image attributes.
