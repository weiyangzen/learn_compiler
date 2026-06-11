# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/skbmod.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/skbmod.json`
- Purpose: selftests for `skbmod` layer-2 packet modification actions.
- Important configuration: visible operations are `set dmac`, `set smac`, `set etype`, `swap mac`, and `ecn`, combined with standard control actions, `index`, and `cookie`.
- Coverage highlights: valid/invalid MAC parsing, valid/invalid EtherType width, swap-mac, control actions (`pipe`, `reclassify`, `drop`, `continue`, `pass`), cookie support, list/get/delete/flush, invalid `goto chain` replace, and ECN marking.
- Dependencies/integration role: defines userspace syntax and expected dump formatting for skb modifier actions; unlike `pedit`, it stays at semantic operation level rather than exposing key encodings.
- Risks: output regexes rely on case-normalization behavior for MACs and EtherType (`0xFEFE`, lowercased MAC on get/list), so printer normalization changes could break tests without semantic regressions.
- Study notes: this file documents that `skbmod` defaults to `pipe` when control is omitted, and that MAC-setting and EtherType-setting are mutually separate subcommands rather than generic field syntax.
