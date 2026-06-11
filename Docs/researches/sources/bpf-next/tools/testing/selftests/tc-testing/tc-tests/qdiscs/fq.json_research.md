# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq.json`
Purpose: option matrix and limit-trimming coverage for `fq`. Important knobs are `limit`, `flow_limit`, `quantum`, `initial_quantum`, `maxrate`, `nopacing`, `refill_delay`, `low_rate_threshold`, `orphan_mask`, `timer_slack`, `ce_threshold`, `horizon`, and `horizon_cap`; one negative test rejects an oversized `initial_quantum`. Dependencies: `nsPlugin`, plus `scapyPlugin` for the trim case. Integration role: validates FQ’s pacing and scheduling-related user ABI as echoed by `tc`. Risks/study notes: several regexes intentionally ignore large parts of the default output because FQ prints many fields; the `ce_threshold` case only checks general presence, not the exact echoed threshold.
