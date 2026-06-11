# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/nat.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/nat.json`
- Purpose: selftests for `nat` action creation, replacement, and deletion on ingress and egress.
- Important configuration: all cases require `nsPlugin`; verification is regex-based against `ls`/`get`; default source prefix renders as `/32`, while keywords `default`, `any`, and `all` render as `0.0.0.0/0`.
- Coverage highlights: both directions, control actions (`pipe`, `continue`, `reclassify`, `jump`, `drop`, default `pass`), cookie support, 32-bit index max/overflow, invalid IP parsing, invalid extra argument rejection, replace rejection for `goto chain`, and delete success/failure by index.
- Dependencies/integration role: these cases define the expected tc CLI contract for NAT action argument parsing and output normalization; they are narrower than runtime datapath tests because they do not inject traffic.
- Risks: output matching assumes exact spacing (`action order ...:  nat ...`) and normalization of IP/prefix text; invalid-IP tests only observe absence of stored action, not stderr diagnostics.
- Study notes: the file makes direction-specific syntax obvious: `nat <ingress|egress> <old> <new> [control] [index] [cookie]`, with wildcard aliases accepted only for the first address operand.
