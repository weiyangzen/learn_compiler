# Research: sources/bpf-next/tools/testing/selftests/zram/zram01.sh

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/zram/zram01.sh`
Purpose: creates zram device(s), formats with a filesystem, fills with zeros, and checks compression effectiveness. Important symbols/config: `dev_num=1`, `zram_max_streams="2"`, `zram_sizes="2097152"`, `zram_mem_limits="2M"`, `zram_filesystems="ext4"`, `zram_algs="lzo"`, plus `zram_fill_fs()`. Dependencies/integration: sourced `zram_lib.sh` provides device creation/setup/mount helpers; reads `/sys/block/zram*/mm_stat` and uses `bc` for ratio formatting. Risks/study notes: assumes compressible zero-fill yields ratio better than 1:1; old-kernel disksize parsing is handled by using raw bytes instead of suffixes.
