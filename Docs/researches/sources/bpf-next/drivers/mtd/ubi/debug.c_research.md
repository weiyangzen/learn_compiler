# Research: sources/bpf-next/drivers/mtd/ubi/debug.c

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

## `sources/bpf-next/drivers/mtd/ubi/debug.c`
Debug and fault-injection implementation. It provides dump helpers for on-flash metadata, creates debugfs controls per UBI device, and exposes both legacy random-failure knobs and `CONFIG_MTD_UBI_FAULT_INJECTION` hooks.

Important symbols/config:
- Dump helpers: `ubi_dump_flash`, `ubi_dump_ec_hdr`, `ubi_dump_vid_hdr`, `ubi_dump_vol_info`, `ubi_dump_vtbl_record`, `ubi_dump_av`, `ubi_dump_aeb`, `ubi_dump_mkvol_req`.
- Debugfs lifecycle: `ubi_debugfs_init()`, `ubi_debugfs_exit()`, `ubi_debugfs_init_dev()`, `ubi_debugfs_exit_dev()`.
- Debugfs I/O dispatch: `dfs_file_read()`, `dfs_file_write()`, `eraseblk_count_*`.
- Power-cut emulation: `ubi_dbg_power_cut()`.
- Under `CONFIG_MTD_UBI_FAULT_INJECTION`, `FAIL_ACTION(...)` generates `should_fail_*()` wrappers around `fault_attr`s.

Dependencies/integration:
- Uses `debugfs`, `seq_file`, and kernel fault-injection infrastructure.
- Per-device files operate by converting `inode`/`file->private_data` back into a `ubi_num` and then calling `ubi_get_device()` / `ubi_put_device()`.
- Consumed by `build.c` during global and per-device initialization.

Risks:
- Debugfs read/write dispatch compares dentry pointers against stored fields; correctness depends on debugfs setup remaining consistent.
- Fault injection can deliberately return header/data corruption cases that drive unusual recovery paths in I/O and fastmap code.
- `detailed_erase_block_info` reads wear-level state under `wl_lock`; useful for diagnostics, but tightly coupled to WL internals.

Study notes:
- This file is operationally important for reproducing rare corruption/recovery cases.
- The random power-cut counter path (`power_cut_min/max/counter`) is separate from the more explicit fault-injection masks in `debug.h`.
