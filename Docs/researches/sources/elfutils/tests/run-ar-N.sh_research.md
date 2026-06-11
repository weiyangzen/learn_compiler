# Research: sources/elfutils/tests/run-ar-N.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-ar-N.sh`
Purpose: tests `ar`’s `-N` instance selector with duplicate member names. It creates `test.ar` containing three distinct `testfile` payloads, then validates targeted extract (`-x -N`) and delete (`-d -N`) behavior via `diff` and `ar -t`. Integration role is command-line semantics for archives with repeated headers, a classic archive edge case. Risk: assumes member ordering is stable and uses plain text payloads, so it checks selection logic rather than broader archive metadata.
