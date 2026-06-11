# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/xsk_reconfig.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/xsk_reconfig.py`
Purpose: reproduce/check a virtio-net race around AF_XDP bind/unbind, XDP attach, and RX ring resize with delayed refill work. Important symbols are `setup_xsk()` using `xdp_helper ... -z` zerocopy bind without fill ring setup, `_get_rx_ring_entries()`, and the two tests that attach/detach XDP or shrink/restore RX rings while the socket is bound. Dependencies are `NetDrvEnv`, `ethtool -g/-G`, `ip`, the `xdp_helper` binary from `net/lib`, and background-process management. Risks/study notes: comments explicitly scope this to virtio-net guests with a particular QEMU setup, failure/skip distinction depends on `xdp_helper` exit codes, and there is a likely formatting bug in `setup_xsk()` because `{xdp_queue_id}` is inside a non-f-string continuation.
