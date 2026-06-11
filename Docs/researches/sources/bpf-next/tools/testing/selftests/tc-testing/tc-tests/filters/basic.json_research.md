# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/basic.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/basic.json`
- Purpose: broad parser/serializer test suite for the `basic` classifier, especially ematch grammar and how tc reprints normalized match expressions.
- Important fields/config: all cases attach an ingress qdisc on `$DEV1`, then use `basic match '...'` with either `classid` or action chains; key syntactic families are `cmp(...)`, `u32(...)`, and `canid(...)`, plus boolean composition (`not`, `and`, `or`) and `trans`/layer selectors.
- Coverage focus: `cmp` over link/network/transport layers, single and multiple actions, `u32` subgrammar for `u8/u16/u32` widths with positive/negative/nexthdr-relative offsets, invalid numeric/mask/offset forms, and CAN ID matching for SFF/EFF combinations and masks.
- Dependencies/integration role: these tests validate tc’s front-end grammar, normalization rules in dumps (`layer link` -> `layer 0`, masked/shifted `u32(...)` rewrites, canonical CAN ordering), and interaction with generic actions like `gact` and `skbedit`.
- Risks and study notes: many assertions depend on exact normalized print forms rather than raw input syntax, so serializer changes can break them without functional regressions; some counts are format-sensitive rather than object-sensitive, such as the dump test expecting `3` matches after apparently creating only two filters, which suggests the printed layout itself is part of the contract being tested.
