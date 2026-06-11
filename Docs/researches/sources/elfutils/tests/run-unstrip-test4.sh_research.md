# Research: sources/elfutils/tests/run-unstrip-test4.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-unstrip-test4.sh`
Purpose: wrapper for a Chromium OS kernel-object case where the stripped object retains limited `.symtab/.strtab` while the debuginfo has the full tables. It checks that `unstrip` can merge those asymmetrical symbol/string tables through the shared harness. Risk/study note: this is an important nontrivial real-world layout unlike the simpler synthetic pairs.
