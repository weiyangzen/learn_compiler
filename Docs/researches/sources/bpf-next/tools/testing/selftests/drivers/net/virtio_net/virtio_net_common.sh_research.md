# Research: sources/bpf-next/tools/testing/selftests/drivers/net/virtio_net/virtio_net_common.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/virtio_net/virtio_net_common.sh`
Purpose: shared setup and debugfs helpers for virtio-net tests targeting two back-to-back devices. Important symbols/config: sets `NETIF_FIND_DRIVER="virtio_net"` and `NUM_NETIFS=2`; `virtio_device_rebind()` unbinds/rebinds through `/sys/bus/virtio/drivers/virtio_net`; `check_virtio_debugfs()` enforces presence of feature-filter files; `virtio_filter_feature_add()`/`clear()` control filtered features. Dependencies: sysfs/debugfs layout for virtio and common selftest environment variables like `NETIFS`. Integration role: abstracts device lookup and debugfs feature filtering for the test suite. Risks/study notes: uses backticks and unquoted expansions in a few places; debugfs absence causes immediate skip.
