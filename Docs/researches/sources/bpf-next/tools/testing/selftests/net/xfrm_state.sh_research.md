# Research: sources/bpf-next/tools/testing/selftests/net/xfrm_state.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/xfrm_state.sh`
- Purpose: multi-topology IPsec/XFRM test suite focused on ICMP error source behavior and PMTU handling through ESP tunnels.
- Important symbols/config: modular setup pipeline (`setup_ns_set_*`, `setup_namespaces`, `setup_network`, `setup_xfrm`, `setup_icmp*_filter`), per-case `test_*` functions, trap-based `run_test` wrapper.
- Dependencies/integration: `lib.sh`, `ip xfrm`, `nft`, `ping`, network namespaces; uses `flag icmp` in XFRM policies/states.
- Risks/study notes: complex subshell/trap flow makes cleanup/reporting subtle; result checks are based on specific ping output text and hardcoded MTU math.
