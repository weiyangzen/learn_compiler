# Research: sources/bpftrace/tests/tools-parsing-test.sh

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/tools-parsing-test.sh`
Purpose: shell harness to dry-run parse all `tools/*.bt` scripts. Important configuration: requires root, finds tool dir, supports `TOOLS_TEST_OLDVERSION` remapping and `TOOLS_TEST_DISABLE` skips, runs `bpftrace -l` then `--unsafe -v --dry-run`. Integration role: regression test for bundled tool scripts. Risks/study notes: parsing success is checked, not runtime behavior.
