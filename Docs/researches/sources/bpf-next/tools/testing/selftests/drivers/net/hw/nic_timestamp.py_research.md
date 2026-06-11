# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/nic_timestamp.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/nic_timestamp.py`
Purpose: validate hardware timestamp configuration APIs over both ioctl and ethtool netlink. Important symbols are the ctypes mirrors of `hwtstamp_config` and `ifreq`, support discovery via `tsinfo_get()`, state retrieval via `SIOCGHWTSTAMP` and `tsconfig_get()`, and paired TX/RX test loops that iterate every reported supported mode/filter. Dependencies are `fcntl.ioctl`, `socket`, `EthtoolFamily`, `NlError`, and `NetDrvEnv`; integration role is API conformance checking between legacy ioctl and netlink control planes. Risks/study notes: `orig_tscfg` is reused and mutated in-place during loops, driver RX filter fallback is allowed only for broader PTP-style modes, and cleanup restores netlink state at the end of each direction test.
