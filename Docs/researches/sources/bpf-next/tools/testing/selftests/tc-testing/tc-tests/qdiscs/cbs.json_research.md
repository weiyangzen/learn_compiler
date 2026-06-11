# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cbs.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cbs.json`
Purpose: parser and echo coverage for `cbs` parameters and class visibility. Important knobs are `hicredit`, `locredit`, `sendslope`, `idleslope`, replace/change/delete, and the implicit child `pfifo` expected under the qdisc; `class show` is expected to expose a `class cbs 1:x`. Dependencies: `nsPlugin` only. Integration role: confirms that CBS installs with the expected shaper parameters and standard child queue. Risks/study notes: regexes assume `offload 0` and a built-in `pfifo` line, so they validate both qdisc config and default child composition.
