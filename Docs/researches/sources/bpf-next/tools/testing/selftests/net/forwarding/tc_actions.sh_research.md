# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_actions.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_actions.sh`
Purpose: broad action regression suite for tc: drop/ok, mirred redirect/mirror, trap, egress-to-ingress redirect, VLAN push, and offload-vs-software parity.

Important symbols/configuration: `tcflags` toggles between `skip_hw` and `skip_sw`; `mirred_egress_test()` parameterizes redirect vs mirror and flower vs matchall classifiers. Notable advanced cases are `mirred_egress_to_ingress_test()`/`_tcp_test()` which combine `ct`, NAT rewrites, `skbedit ptype host`, and mirred back to the same device ingress.

Dependencies: `tc_common.sh`, `lib.sh`, `ncat`, `mausezahn`, conntrack/tc action support.

Integration role: validates multiple tc action pipelines in a small L2/L3 lab and then reruns under offload if available.

Risks/study notes: switch port MACs are temporarily swapped to make redirection paths deterministic; the TCP egress-to-ingress test creates temp files and depends on local socket connectivity within the VRF.
