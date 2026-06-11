# Research: sources/bpf-next/tools/testing/selftests/zram/zram_lib.sh

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/zram/zram_lib.sh`
Purpose: shared shell library for zram tests, handling privilege checks, module/device lifecycle, sysfs configuration, filesystem/swap setup, mounting, and cleanup. Important symbols/config: global lifecycle markers (`dev_makeswap`, `dev_mounted`, `module_load`, `sys_control`), `ksft_skip=4`, kernel-version parsing for deprecated `max_comp_streams`, and helpers like `zram_load()`, `zram_cleanup()`, `zram_set_disksizes()`, `zram_makefs()`, `zram_makeswap()`. Dependencies/integration: manipulates `/sys/class/zram-control`, `/sys/block/zram*`, `modprobe/rmmod`, `mkswap/swapon/swapoff`, and mount utilities. Risks/study notes: requires root, handles old vs new kernel interfaces, and often logs failures without immediate exit, so callers must inspect end-state and `ERR_CODE`.
