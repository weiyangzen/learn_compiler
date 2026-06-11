# Research: sources/elfutils/tests/run-strip-test-many.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-test-many.sh`
Purpose: stresses `strip`/`unstrip` on a file expanded to ~64k sections via `addsections 65535`. Key configuration is dual coverage of `strip -o ... -f ...`, `strip -g`, and in-place `strip`, with file-size reduction and `elflint` checks accumulated in `status` instead of relying purely on `set -e`. Integration role is extended-section-number coverage for split-debug generation and recombination; risk is dependence on GNU `stat -c%s` and a simple “smaller than original” heuristic rather than structural diffing after in-place strip.
