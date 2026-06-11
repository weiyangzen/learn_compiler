# Research: sources/bpf-next/tools/testing/selftests/drivers/net/dsa/test_bridge_fdb_stress.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/test_bridge_fdb_stress.sh`
Purpose: concurrency stress for DSA bridge FDB offload by hammering `bridge fdb add/del` in a background loop while repeatedly dumping the FDB in foreground. It uses one provided test interface, a temporary `br0`, and leaves pass/fail largely to absence of kernel errors; study note: it does not assert user-space return values beyond basic setup and explicitly asks the reader to inspect kernel logs.
