# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_shblocks.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_shblocks.sh`
Purpose: tests shared tc blocks and `indev` matching within a block attached to multiple devices.

Important symbols/configuration: both switch ports attach `ingress_block 22 egress_block 23` via clsact; `shared_block_test()` proves one block rule sees traffic from both ports, while `match_indev_test()` differentiates packets by incoming device within the shared block.

Dependencies: `tc_common.sh`, `lib.sh`, harness helper `check_tc_shblock_support`.

Integration role: validates shared-block semantics and per-port metadata preservation across shared attachment points.

Risks/study notes: both hosts use the same IP and both switch ports the same IP/MAC target model, so the test isolates block behavior rather than L3 forwarding correctness.
