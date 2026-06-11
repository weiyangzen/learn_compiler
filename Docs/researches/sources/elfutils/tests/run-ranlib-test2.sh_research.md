# Research: sources/elfutils/tests/run-ranlib-test2.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-ranlib-test2.sh`
Purpose: compares `ranlib` output on a real fixture archive against a preindexed reference.

Important symbols/configuration: parameters `original`, `indexed`, optional `noindex`; after `ranlib`, the script blanks 12 bytes at offset 24 with `dd` to normalize timestamp differences unless `noindex` is set.

Dependencies/integration: depends on `src/ranlib`, fixture archives, `dd`, and `cmp`. It is the core reusable body for later ranlib tests.

Risks/study notes: timestamp normalization is the main subtlety. The script assumes archive layout stability enough that offset 24 is the index date field.
