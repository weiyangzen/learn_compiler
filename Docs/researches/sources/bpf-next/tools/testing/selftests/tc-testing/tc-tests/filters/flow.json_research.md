# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/flow.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/flow.json`
- Purpose: declarative tests for the `flow` classifier, centered on key selection and arithmetic/bitwise transformations used for classification hashing/mapping.
- Important fields/config: ingress setup on `$DEV1`; main syntax families are `map key ...` and `hash keys ...`, with operations `and`, `or`, `xor`, `rshift`, and `addend`; some cases add `divisor`, `baseclass`, `match`, and `action`.
- Coverage focus: a wide list of selectable keys (`dst`, `src`, `proto`, `proto-src`, `proto-dst`, `iif`, `priority`, `mark`, `nfct*`, `rt-classid`, `sk-uid`, `sk-gid`, `vlan-tag`, `rxhash`), list/show, change/replace/delete, and one combined classifier/action/ematch case.
- Dependencies/integration role: validates tc’s flow-classifier parser and the dump format that expands numeric operations (`rshift 0x1f` prints as `31`) while binding classification results to `baseclass`.
- Risks and study notes: there is minor metadata drift, including two tests named “nfct-src” where one actually targets `nfct-dst`; the delete case verifies absence with a regex containing `addend 0x88`, which does not match the created object and therefore proves less than it appears.
