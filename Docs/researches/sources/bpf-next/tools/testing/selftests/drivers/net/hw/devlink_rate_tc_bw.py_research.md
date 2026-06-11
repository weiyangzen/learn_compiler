# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/devlink_rate_tc_bw.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/devlink_rate_tc_bw.py`
Purpose: verify VF devlink-rate traffic-class bandwidth distribution, especially 20/80 share between TC3/TC4 with and without explicit TC mapping. Important components are `BandwidthValidator`, switchdev/SR-IOV/VF/representor setup (`setup_vf`, `get_vf_info`, `setup_bridge`, `setup_devlink_rate`), VLAN mapping on the VF, parallel iperf measurement via `measure_bandwidth`/`run_bandwidth_test`, and mlx5-specific pass/xfail handling. Dependencies are extensive: SR-IOV, representors, devlink rate netlink, bridge, VLAN, remote iperf; risk note: the test hardcodes a 1 Gbps tx cap and 12% tolerance.
