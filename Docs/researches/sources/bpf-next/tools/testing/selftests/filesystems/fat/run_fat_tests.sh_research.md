# Research: sources/bpf-next/tools/testing/selftests/filesystems/fat/run_fat_tests.sh

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/fat/run_fat_tests.sh`
Purpose: end-to-end FAT test driver that creates a 1 MiB loopback image, formats it as VFAT, mounts it, and checks `RENAME_EXCHANGE` behavior both in the mount root and across a subdirectory.

Important symbols/configuration: `create_loopback`, `mount_image`, `rename_exchange_test`, `rename_exchange_subdir_test`, `cleanup` trap. It uses `sudo` for mount and file operations and `sync -f` before content checks.

Dependencies/integration: external tools `mkfs.vfat`, `mount`, `umount`, `truncate`, `grep`, `tee`, and the compiled `rename_exchange` helper.

Risks/study notes: `mount_image()` and test operations require passwordless or interactive `sudo`; not self-contained for restricted CI. `cleanup()` uses `mountpoint -q` correctly before unmounting, but environment-specific failures will surface as shell exits because `set -euo pipefail` is enabled.
