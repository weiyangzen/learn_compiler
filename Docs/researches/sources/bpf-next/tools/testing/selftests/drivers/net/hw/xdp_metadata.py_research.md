# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/xdp_metadata.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/xdp_metadata.py`
Purpose: verify device-bound XDP metadata kfunc support, currently for RX RSS hash extraction. Important symbols are `_load_xdp_metadata_prog()` which loads all programs from `xdp_metadata.bpf.o`, pins them, attaches one by name, and resolves its map IDs; `_send_probe()` for one TCP/UDP exchange; and `test_xdp_rss_hash()` which writes setup state to `map_xdp_setup` and inspects `map_rss` counters/hash/type. Dependencies are `bpftool`, `ip link xdpdrv pinned`, `NetDrvEpEnv`, `NetdevFamily`, BPF map helper wrappers, and remote `socat`. Risks/study notes: the test assumes exact map names/program names from an unseen BPF object, uses device-advertised `xdp-rx-metadata-features` to gate execution, and only checks nonzero hash plus `L4` bit rather than validating the hash value itself.
