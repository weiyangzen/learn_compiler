# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/dualpi2.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/dualpi2.json`
Purpose: option matrix for `dualpi2` qdisc creation. Important knobs are `memlimit`, RTT-derived tuning (`typical_rtt`, `max_rtt`), `any_ect`, `overflow`, `drop_enqueue`, `no_split_gso`, and integer/packet forms of `step_thresh`, `min_qlen_step`, `coupling_factor`, and `classic_protection`; regexes also lock expected derived `target`, `tupdate`, `alpha`, and `beta`. Dependencies: `nsPlugin` only. Integration role: parser plus parameter-derivation verification for this AQM. Risks/study notes: derived control constants are part of the contract here, so implementation changes to the tuning formula will require test updates even if behavior remains acceptable.
