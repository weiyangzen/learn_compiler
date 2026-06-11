# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/nk_qlease.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/nk_qlease.py`
Purpose: tests netkit queue leasing and interaction with io_uring memory providers. Important symbols are `test_attrs()` checking `NetdevFamily.queue_get()` lease metadata, `test_iou_zcrx()` steering traffic from a physical queue into a leased guest queue, `test_attach_xdp_with_mp()` proving XDP attach fails while an io-uring provider is active, and `test_destroy()` validating cleanup across netkit deletion and later direct-host reuse. Dependencies are `NetDrvContEnv`, `NetNSEnter`, `EthtoolFamily`, `NetdevFamily`, `ethtool`, `ip`, the `iou-zcrx` helper, and timing helpers like `wait_port_listen`; integration role is end-to-end validation of queue leasing semantics across namespace and memory-provider boundaries. Risks/study notes: this test is timing-sensitive, mutates topology irreversibly near the end (`test_destroy` must run last), and assumes async provider cleanup can be observed shortly after process termination.
