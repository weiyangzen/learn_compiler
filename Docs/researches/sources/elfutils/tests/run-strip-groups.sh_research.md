# Research: sources/elfutils/tests/run-strip-groups.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-strip-groups.sh`
Purpose: validates that stripping a DWARF4 C++ object with section groups still yields lint-clean main and debug outputs. Important configuration: uses `strip -o $outfile -f $dbgfile $infile` on `testfile58`, then runs `elflint -q` on input and main output and `elflint -q -d` on the debug file. Dependencies are `strip`, `elflint`, and `testfile58`. Integration role: regression for group-section preservation/splitting during strip. Risk/study note: no golden text; correctness is delegated to elflint acceptance.
