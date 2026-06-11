# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/matchall.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/matchall.json`
Purpose: coverage for `tc filter ... matchall` add/get/show/delete paths on ingress, egress, and `clsact` ingress. Important knobs exercised are `protocol` (`ip`/`ipv4`/`ipv6`/`all`), `prio` bounds, `handle` up to `0xffffffff`, `classid`, `chain`, `skip_hw`/`skip_sw`, and actions `ok/pass`, `drop`, `continue`, `reclassify`, `police`; verification is mostly regex against `tc filter get/show` text. Dependencies are `nsPlugin`, pre-created qdiscs (`ingress`, `prio`, `clsact`), and action objects for police-flag validation. Integration role: parser/output regression suite for matchall plus object lifetime checks when deleting one filter, all filters, or by chain. Risks/study notes: output aliases matter (`protocol ipv4` echoes as `ip`), negative cases rely on exact exit codes `255/2/1`, and one delete test’s regex appears suspicious (`handle 0x2` paired with `flowid 1:2` although setup used `1:3`), so treat that case as a potential test maintenance bug.
