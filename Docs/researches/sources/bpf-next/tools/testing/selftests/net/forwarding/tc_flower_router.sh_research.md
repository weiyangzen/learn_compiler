# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_router.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_router.sh`
Purpose: tests flower `indev` matching on router egress, where ingress interface information must survive L3 forwarding.

Important symbols/configuration: 3-subnet routed topology; `match_indev_egress_test()` installs two egress rules on `$rp3` keyed by `indev $rp1` vs `indev $rp2`, then sends one packet from each source network to `$h3`.

Dependencies: `tc_common.sh`, `lib.sh`, routing enabled in setup, tc offload check.

Integration role: ensures routed skb metadata exposes original ingress port to egress flower classification.

Risks/study notes: only offload mode is executed (`tests_run` only after `tc_offload_check` success with `tcflags="skip_sw"`), so this file is specifically aimed at hardware datapaths.
