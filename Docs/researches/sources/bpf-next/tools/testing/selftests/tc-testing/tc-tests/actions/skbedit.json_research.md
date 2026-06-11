# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/skbedit.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/skbedit.json`
- Purpose: parser/lifecycle tests for `skbedit` metadata rewriting.
- Important configuration: supported knobs visible here are `mark[/mask]`, `prio`/`priority`, `queue_mapping`, `ptype`, `inheritdsfield`, control actions, `index`, and `cookie`; batch tests compose many actions in a single `tc actions add/del`.
- Coverage highlights: 32-bit mark and index boundaries, mark-mask parsing and invalid formats, replacing a mask, priority parsing, queue mapping max-range rejection, accepted packet types (`host`, `otherhost`, plus list fixture uses `broadcast`), control actions (`pipe`, `reclassify`, `pass`, `drop`, `jump`, `continue`), cookies, list/flush/delete, invalid `goto chain` replace, and 32-action batch add/delete with all parameters.
- Dependencies/integration role: validates tc’s CLI/frontend behavior for skb metadata edits and its ability to marshal many action instances in one command.
- Risks: text output spacing varies across regexes (`skbedit  mark` vs `skbedit queue_mapping`), making the file sensitive to formatter changes; batch tests depend on shell quoting and parser acceptance of combined parameters order.
- Study notes: this file shows that `prio` and `priority` are interchangeable in the CLI surface, and that `mark` supports explicit masks while `queue_mapping` appears bounded to 16 bits.
