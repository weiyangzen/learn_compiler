# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/common.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/common.sh`
Purpose: shared test library for OVPN scenarios, covering environment defaults, namespace/interface creation, listener management, peer registration, JSON notification comparison, and cleanup. Important configuration is driven by `OVPN_*` env vars (`OVPN_PROTO`, `OVPN_ALG`, `OVPN_FLOAT`, `OVPN_SYMMETRIC_ID`, `OVPN_ID_OFFSET`, file paths), while key helpers include `ovpn_cmd_ok/fail/mayfail`, `ovpn_setup_ns`, `ovpn_add_peer`, `ovpn_setup_listener`, `ovpn_compare_ntfs`, and `ovpn_cleanup`. Dependencies are `ktap_helpers.sh`, `ip`, `jq`, `awk`, `sed`, the built `ovpn-cli`, and the YNL Python CLI; integration role is the common substrate sourced by all ovpn test scripts. Risks/study notes: cleanup is aggressive (`killall` on the CLI basename, netns sweeping by prefix), listener startup uses timing sleeps, and JSON comparison intentionally normalizes ordering/ifindex but only for the visible fields in `OVPN_JQ_FILTER`.
