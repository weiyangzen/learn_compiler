# Research: sources/bpf-next/tools/testing/selftests/drivers/net/virtio_net/basic_features.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/virtio_net/basic_features.sh`
Purpose: validates basic back-to-back virtio-net connectivity and the effect of filtering `VIRTIO_NET_F_MAC` via debugfs. Important symbols: `initial_ping_test()` checks baseline connectivity; `f_mac_test()` verifies `addr_assign_type` reflects whether permanent MAC feature is exposed, while connectivity still works; `setup_prepare()` / `setup_cleanup()` rebind devices and clear feature filters around each scenario. Dependencies: `virtio_net_common.sh`, forwarding `lib.sh`, VRF helpers presumed from shared libs, debugfs support. Integration role: high-level feature toggle/regression test for virtio-net debug instrumentation. Risks/study notes: rebind-heavy flow is disruptive and assumes a specific two-NIC topology.
