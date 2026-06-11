# Research: sources/elfutils/tests/run-retain.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-retain.sh`
Purpose: checks support for GNU retain section flag reporting and validation. Important configuration: expected `readelf -S` output must render `.data.retain` with flags `WAR`, and the legend must include `R (GNU retain)`; then `elflint --gnu` must accept the object. Dependencies are `readelf`, `elflint`, and `testfile-retain.o`. Integration role: ABI/tooling regression for newer section-flag semantics. Risk/study note: this is both presentation and validator coverage.
