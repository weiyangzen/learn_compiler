# Research: sources/binutils-gdb/gold/testsuite/icf_string_merge_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_string_merge_test.sh`
Purpose: post-link oracle ensuring no getter pair was folded. It compares addresses for `get1`, `get2`, and `get3` in `icf_string_merge_test.stdout`; integration is a straightforward address-distinctness check. Risk/study: no map-file reasoning, so it only sees final symbol identity.
