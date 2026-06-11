# Research: sources/bpf-next/tools/testing/selftests/net/ioam6_parser.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ioam6_parser.c`
- Purpose: packet-level validator for IOAM6 packets emitted by `ioam6.sh`, using an AF_PACKET socket to inspect final IPv6+HBH+IOAM bytes.
- Important symbols/configuration:
  - `ioam_config` plus static `node1`/`node2` mirror Alpha/Beta values from the shell script.
  - Huge enum of `TEST_OUT_*` / `TEST_IN_*` IDs; `str2id()` maps shell test names to IDs.
  - `check_header()` validates namespace/type plus `overflow`, `nodelen`, `remlen` for each scenario.
  - `check_data()` walks trace payload according to IOAM trace bits and expected node config.
- Dependencies/integration:
  - Depends on Linux UAPI structs from `<linux/ioam6.h>` and `<linux/ipv6.h>`.
  - Called by `ioam6.sh` with eight positional args: interface, test name, src, dst, trace type, trace size, namespace, mode.
  - Binds AF_PACKET/SOCK_DGRAM to `ETH_P_IPV6` and filters packets in userspace.
- Risks/notes:
  - `str2id()` is long and manually synchronized with shell-generated test names; drift is a maintenance hazard.
  - Padding checks use chained `&&` in some places, so they only fail if all bytes are wrong, not if any single byte is wrong.
  - `ipv6_addr_equal()` compares raw `s6_addr32`; correctness assumes standard `struct in6_addr` layout from kernel headers.
  - Good study target for exact IOAM trace field decoding and how shell-driven tests map into byte-level expectations.
