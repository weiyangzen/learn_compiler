# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/csum.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/csum.py`
Purpose: wrap the existing `csum` binary to test NIC RX/TX checksum offload over IPv4/IPv6 using a remote peer. Important helpers are `test_receive`, `test_transmit`, `test_builder`, and `check_nic_features()` which probes ethtool active bits for tx/rx checksum capabilities before generating cases. Integration role is orchestration rather than packet crafting; risk note: it depends on `cfg.bin_local/bin_remote` deployment and skips large parts of the matrix when offloads are disabled.
