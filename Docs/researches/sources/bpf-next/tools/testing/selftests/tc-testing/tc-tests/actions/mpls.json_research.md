# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/mpls.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/mpls.json`
- Purpose: tc-testing vectors for `mpls` action subcommands `dec_ttl`, `pop`, `push`, and `mod`.
- Important configuration: common harness schema plus pervasive flush-on-setup. Output verification is mostly regex against `tc actions list/get action mpls`; cookie handling is explicitly tested, including a max-length-looking hex payload.
- Coverage highlights: accepted control actions for `dec_ttl` (`pipe`, `pass`, `drop`, `reclassify`, `continue`, `jump`, `trap`); `pop` requires `protocol`; `push` requires `label` and defaults to `protocol mpls_uc`; `mod` validates field-wise MPLS metadata edits (`label`, `tc`, `ttl`, `bos`). The suite exercises upper/lower bounds and illegal combinations for label/tc/ttl/bos/protocol.
- Dependencies/integration role: this is parser/pretty-printer coverage for tc’s MPLS action frontend, not packet-path validation; replace/delete/flush tests ensure action lifecycle behavior remains stable under the tc action API.
- Risks: assertions depend on exact textual normalization such as `push` rendering `protocol mpls_uc`, `mod` rendering as `modify`, and numeric conversions (`0xfffff` => `1048575`); no JSON verification here, so tests are more exposed to formatting churn.
- Study notes: visible invariants include reserved/invalid MPLS label handling (`label 3` rejected for `mod`), strict TTL range `1..255`, TC range `0..7`, BOS range `0..1`, and prohibition on irrelevant fields for `dec_ttl`/`pop`.
