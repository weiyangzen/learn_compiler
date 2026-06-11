# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq_pie.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq_pie.json`
Purpose: very small `fq_pie` subset covering a high-flow-count creation case and limit trimming. Important symbols are `flows 65536` and runtime `limit` reduction from 10 to 1 after injected packets. Dependencies: `nsPlugin`, `scapyPlugin` for the trim case. Integration role: catches at least one parser edge and one reconfiguration path for FQ-PIE. Risks/study notes: the “invalid number of flows” title does not match the expected success path, so the note/name likely reflects historical intent rather than current behavior.
