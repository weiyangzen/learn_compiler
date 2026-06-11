# Research: sources/bpf-next/tools/testing/selftests/net/io_uring_zerocopy_tx.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/io_uring_zerocopy_tx.sh`
- Purpose: orchestrates two namespaces and runs the transmitter/receiver pair for zerocopy transmit modes over IPv4/IPv6 and TCP/UDP.
- Important symbols/configuration:
  - Binaries: `BIN_TX=./io_uring_zerocopy_tx`, `BIN_RX=./msg_zerocopy`.
  - Creates `NS1` and `NS2`, a `veth0` pair with jumbo MTU `65535`, fixed MACs, and fixed IPv4/IPv6 addresses.
  - Auto mode: with no args, loops over IP versions and modes `1..3`, invoking UDP then TCP subtests.
  - Temporarily forces `kernel.io_uring_disabled=0` if needed.
- Dependencies/integration:
  - Hard-depends on `ip`, `sysctl`, and the two test binaries.
  - Receiver is started in `NS2`; sender in `NS1`; `RXMODE` may differ from transmit mode for packet/raw_hdrincl cases.
- Risks/notes:
  - Cleanup deletes namespaces unconditionally; partial setup failure may emit noisy cleanup errors.
  - `EXTRA_ARGS` is expanded unquoted in `do_test()`, which is intentional for option forwarding but shell-sensitive.
  - This script is the topology/setup half; correctness of data-path assertions is delegated to `msg_zerocopy` and sender exit status.
