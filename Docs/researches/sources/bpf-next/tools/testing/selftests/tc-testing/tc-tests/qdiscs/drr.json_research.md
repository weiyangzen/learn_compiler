# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/drr.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/drr.json`
Purpose: minimal `drr` coverage for root qdisc create/delete, absence of default classes, and rejection of reserved `classid ffff:ffff`. Important symbols are root handle usage (`1:` or `ffff:`), explicit filter/class setup under `ffff:`, and the negative class-add against `TC_H_ROOT`. Dependencies: `nsPlugin`; one test needs basic and `u32` filters to create the classful context. Integration role: sanity layer for DRR plus one kernel-facing classid validation rule. Risks/study notes: class-show expectation of zero matches is meaningful here because DRR only exposes classes when explicitly added.
