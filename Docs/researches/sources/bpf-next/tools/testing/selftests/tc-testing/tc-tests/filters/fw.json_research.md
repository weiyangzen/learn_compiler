# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/fw.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/fw.json`
- Purpose: extensive coverage for the `fw` classifier, including handle/mask parsing, protocol/prio/classid semantics, action attachment by value and reference, replacement, and deletion selectors.
- Important fields/config: all cases use ingress on `$DEV1` unless explicitly testing class/qdisc integration; syntax under test includes `handle` with optional masks, `prio`, `protocol`, `classid`/`flowid`, action forms (`ok`, `continue`, `pipe`, `drop`, `reclassify`, `jump`, `goto chain`, `police`), `cookie`, and explicit action `index`.
- Coverage focus: numeric boundary checks for prio/handle/mask, hex vs decimal parsing, omitted mandatory arguments, protocol variants (`all`, `ip`, `ipv6`, `arp`, `802_3`), duplicate priority conflicts across protocols, shared action indexes, police parameters including `linklayer atm`, broad delete selectors, and replace behavior preserving references to classes.
- Dependencies/integration role: this file ties together tc filter parsing with generic actions, policing, qdisc/class hierarchy, and reference counting; the last two cases explicitly probe whether replacing an `fw` filter preserves or clears class references in the scheduler tree.
- Risks and study notes: there are visible documentation-quality issues, such as test names calling `65535` a “32-bit maximum” for `prio`, a typoed `verifyCmd` missing `get` for the invalid-parent case, and some negative-delete assertions that validate survival via only loosely related regexes; still, the file is valuable as a map of user-visible `fw` syntax and lifecycle behavior.
