# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_smc.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_smc.c`
- Purpose: validates a BPF-controlled SMC policy test scenario, including UEID setup, isolated netns addressing, and policy-map-based fallback/blocking decisions across several logical links.
- Important symbols/config: optional generic-netlink UEID management on non-s390x (`get_smc_nl_family_id()`, `smc_ueid()`); `setup_netns()` creates loopback aliases; `smc_policy_ip` map keys are `(sip,dip)` and values contain `mode`; `test_topo()` runs four connections and checks `smc_cnt`/`fallback_cnt`.
- Dependencies: `bpf_smc.skel.h`, `network_helpers.h`, `netns_new`, generic netlink APIs, sysctl `/proc/sys/net/smc/hs_ctrl`.
- Integration role: combines BPF map policy with real socket connection attempts to emulate transparent SMC protocol replacement and controlled fallback decisions.
- Risks: depends on kernel SMC support, generic netlink family availability, UEID management permissions, and loopback-based SMC behavior; unsupported environments are explicitly skipped.
- Study notes: the main ABI surface here is not TC but protocol selection/fallback control. The test topology commentary explains why some paths should stay on SMC and others should force fallback.
