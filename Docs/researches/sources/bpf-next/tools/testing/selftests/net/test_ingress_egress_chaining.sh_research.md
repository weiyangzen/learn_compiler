# Research: sources/bpf-next/tools/testing/selftests/net/test_ingress_egress_chaining.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_ingress_egress_chaining.sh`
- Purpose: simple root-only shell test for tc chaining from ingress redirect to egress and back into ingress across two veth pairs and one netns.
- Important configuration: requires modules `act_mirred`, `cls_flower`, `sch_ingress`; creates two veth pairs, puts one peer in a namespace, and installs ingress qdiscs on `veth1`/`veth2` plus a `clsact` egress rule on `peer1`.
- Flow: ingress filters redirect all traffic between `veth1` and `veth2`; an egress filter on `peer1` redirects packets to `veth1` ingress, bypassing the normal veth pipe; `udpgso_bench_rx` and `udpgso_bench_tx` then run TCP traffic to validate the chain.
- Dependencies: compiled `./udpgso_bench_rx` and `./udpgso_bench_tx`, `tc`, `ip`, module metadata via `modinfo`, and namespace support.
- Integration role: validates specific tc mirroring/redirection path composition rather than generic routing or bridge behavior.
- Risks/study notes: module check failure message always says “Need act_mirred module” even for other modules; cleanup kills all `udpgso_bench_rx` globally, which is coarse.
