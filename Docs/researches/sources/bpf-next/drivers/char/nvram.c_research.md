# Research: sources/bpf-next/drivers/char/nvram.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/nvram.c`
- Purpose: exposes platform NVRAM/CMOS contents as `/dev/nvram`, with checksum-aware read/write paths and limited maintenance ioctls.
- Important symbols: x86 `arch_nvram_ops` implementation (`pc_nvram_read`, `pc_nvram_write`, checksum helpers); misc-device file ops `nvram_misc_read/write/ioctl/open/release`; state guards `nvram_open_cnt`, `nvram_open_mode`, `nvram_mutex`, `nvram_state_lock`.
- Configuration/dependencies: architecture branches for `CONFIG_X86`, `CONFIG_PPC`, `CONFIG_M68K`; x86 code depends on `rtc_lock`, CMOS access macros, and checksum layout constants; optional `/proc/driver/nvram` decoding under `CONFIG_PROC_FS`.
- Integration role: bridges generic `nvram_read()/write()/get_size()` APIs to user space via misc device `NVRAM_MINOR`, and exports `arch_nvram_ops` for in-kernel use.
- Risks/study notes: reads/writes fail with `-EIO` when checksum is invalid; open logic enforces exclusive/write serialization rather than per-call locking alone; write path copies one page at a time and truncates at `nvram_size`.
