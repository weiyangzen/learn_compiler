# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/sample.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/sample.json`
- Purpose: coverage for `sample` action argument validation, replacement, and deletion.
- Important configuration: mandatory arguments are `rate` and `group`; default control appears as `pipe`; optional `trunc`, `index`, and `cookie` are validated through `get`/`list`.
- Coverage highlights: supported controls (`continue`, `drop`, `reclassify`, `pipe`, `jump`, default/pass on replace fixture), required-argument failures, 32-bit max tests for `rate`, `group`, `trunc`, and `index`, invalid overflow cases, replace flows for each major argument, delete by valid/invalid index, and `goto chain` rejection on replace.
- Dependencies/integration role: this file defines the expected userspace CLI contract for packet sampling configuration, including tc’s printed representation `rate 1/N group G`.
- Risks: duplicate test names/content appear for missing `group` (`4203` and `14a7`), which is harmless for JSON but weakens uniqueness; regexes depend on exact pretty-printing of `trunc_size` and default control text.
- Study notes: the file shows `sample` is mostly a compact argument parser test surface; unlike `mirred` or `pedit`, no runtime traffic verification or JSON output checks appear.
