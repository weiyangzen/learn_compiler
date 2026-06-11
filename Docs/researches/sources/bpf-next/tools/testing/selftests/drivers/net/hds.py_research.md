# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hds.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hds.py`
Purpose: validate ethtool netlink `rings_get`/`rings_set` handling for TCP header/data split (HDS), threshold programming, XDP interactions, and legacy ioctl non-interference. Important functions are `_get_hds_mode`, `_defer_reset_hds`/`_hds_reset`, `set_hds_enable/disable`, threshold setters, XDP tests, and ioctl perturbation helpers; the test passes an `EthtoolFamily()` object as `netnl` because ring operations are ethtool netlink calls. Risk/study note: `set_xdp` and `enabled_set_xdp` are each defined twice, with later definitions shadowing earlier ones, which is easy to miss during maintenance.
