# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_lib.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_lib.sh`
Shared helper library for the ethtool shell suites. It derives link-mode bit mappings from `/usr/include/linux/ethtool.h` with awk (`speeds_arr_get`), parses supported/advertised modes from `ethtool` output (`dev_speeds_get`), computes common/different speeds, and wraps `ethtool -s` in `ethtool_set`; risk note: both kernel headers and ethtool textual layout are treated as a stable API even though they are not.
