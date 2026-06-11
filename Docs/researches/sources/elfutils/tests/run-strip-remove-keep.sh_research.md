# Research: sources/elfutils/tests/run-strip-remove-keep.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-remove-keep.sh`
Purpose: exhaustive strip/unstrip regression script for section retention/removal behavior across a 32-bit executable and a 64-bit shared object. Important pieces are the option matrix around `--keep-section`, `--remove-section`, `-g`, `--remove-comment`, plus golden `readelf -S` outputs that assert exact section counts, ordering, types, and `.gnu_debuglink` placement; it depends on `test-subr.sh`, built `strip`, `elflint`, and `readelf`. Integration role is to lock down how split debug files represent stripped sections as `NOBITS` while main outputs retain or drop selected tables; risk is high brittleness to any intentional layout/offset change, but that brittleness is precisely what makes it valuable for ELF ABI/tooling regressions.
