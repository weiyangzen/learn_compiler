# Research: sources/bpf-next/tools/testing/selftests/drivers/net/microchip/ksz9477_qos.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/microchip/ksz9477_qos.sh`
- Purpose: Microchip KSZ QoS selftest for port default priority, apptrust ordering (`dscp`, `pcp`, `pcp dscp`), and the global DSCP map, using a 4-port bridge topology with no host IP assignment to keep counters clean.
- Key symbols/config: `run_test()` is the core oracle; it derives expected internal priority from apptrust state, then validates packet/byte deltas plus `rx_hi` / `tx_hi` ethtool counters. DSCP map management is split across `get_dscp_prios()`, `init_dscp_prios()`, `set_and_verify_dscp()`, and `restore_priorities()`.
- Dependencies/integration: pulls in `tc_common.sh` and `lib.sh`, requires `jq`, `mausezahn`, `dcb`, `ip`, and ethtool stats helpers. It integrates with the generic selftests harness via `ALL_TESTS`, `setup_prepare`, `cleanup`, `tests_run`.
- Risks/study notes: behavior is explicitly tied to undocumented KSZ “high priority” thresholds and byte counters that include/exclude FCS differently, so the `ETH_FCS_LEN` adjustment is central. Several waits are hard-coded (`sleep 6`), so timing sensitivity is part of the test design.
