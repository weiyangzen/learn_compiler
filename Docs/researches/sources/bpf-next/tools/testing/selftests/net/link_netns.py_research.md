# Research: sources/bpf-next/tools/testing/selftests/net/link_netns.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/link_netns.py`
Python selftest for link creation semantics around `netns`, `link-netns`, and `peer netns`: `test_event()` verifies no stray rtnetlink notifications, `test_link_net()` checks `link_netnsid` propagation across multiple device types, and `test_peer_net()` does the same for pair devices like `veth`/`vxcan`/`netkit`. It depends on the Python helpers for namespaces, `ip`, and `RtnlFamily`; integration is as a direct `ksft_run()` Python test. Risks: assumptions about device-type support and `link_netnsid` behavior vary by kernel/config, and asynchronous notification timing is only loosely synchronized with `sleep(1)`. Study note: `validate_link_netns()` uses `ip -d -j` rather than netlink wrappers for the authoritative check.
