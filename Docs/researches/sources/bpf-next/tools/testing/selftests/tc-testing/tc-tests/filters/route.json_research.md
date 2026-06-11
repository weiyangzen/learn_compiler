# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/route.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/route.json`
Purpose: exercises `route` classifier parsing, listing, actions, deletion, and class reference retention after `replace`. Important symbols are `from`, `to`, `fromif`, `classid`, multi-action chains (`skbedit ... pipe` then `gact drop`), and parent contexts `ffff:` ingress or `10:` classful root. Dependencies: `nsPlugin`, ingress qdisc or `drr` root plus classes for the replace/delete-class regression. Integration role: validates route classifier textual formatting and that replacing a route filter does not drop the class reference. Risks/study notes: regexes accept dynamic `chain [0-9]+`, so output order is intentionally loose; coverage is IPv4-only and heavily tied to `tc filter ls/show` string form.
