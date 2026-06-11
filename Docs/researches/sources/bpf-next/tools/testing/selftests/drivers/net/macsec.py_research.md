# Research: sources/bpf-next/tools/testing/selftests/drivers/net/macsec.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/macsec.py`
Purpose: MACsec selftests covering offload API semantics, resource limits on netdevsim, offload state reflection, and VLAN-over-MACsec with offload toggling. Important symbols are `_setup_macsec_devs()`, `_setup_macsec_sa()`, `_setup_vlans()`/`_setup_vlan_ips()`, `_get_macsec_offload()`, `_require_macsec_offload()`, and tests like `test_offload_api()`, `test_max_secy()`, `test_offload_state()`, `test_vlan()`, and `test_vlan_toggle()`. Dependencies are `NetDrvEpEnv`, `ip macsec`, `ethtool -k`, remote endpoint coordination, and optionally netdevsim debugfs VLAN inspection via `get_local_nsim_dev()`. Risks/study notes: local offload and remote software MACsec are intentionally asymmetric, interface names are PID-prefixed to fit `IFNAMSIZ`, and nsim cannot exercise the offloaded data path so some ping checks are intentionally skipped.
