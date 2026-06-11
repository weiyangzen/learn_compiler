# Research: sources/elfutils/tests/run-typeiter.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-typeiter.sh`
Purpose: base regression script for `typeiter` and `typeiter2` across normal DWARF and `.debug_types`/type-unit inputs. Key checks are `typeiter` printing `ok`, and `typeiter2` resolving concrete type names/offsets like `s1`, `A`, and `B`; comments capture how the fixtures were produced with `-fdebug-types-section`. Integration role is libdw type-unit traversal coverage; risk is that expected offsets are fixture-specific and may change if the sample binaries are rebuilt differently.
