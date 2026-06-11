# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip6.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip6.sh`
- Purpose: IPv6-underlay variant of the GRE decap-error test.
- Key symbols/config: same structure as the IPv4 version, but `ipip_payload_get()` emits inner IPv6 bytes and outer traffic is sent with `-6` / `next=47`.
- Dependencies/integration: same tunnel and devlink helper stack; topology uses `ip6gre` with `ttl inherit`.
- Risks/study notes: as with the IPv4 variant, this is a raw-packet conformance test; small encoding errors will invalidate the scenario.
