# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/sfb.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/sfb.json`
Purpose: parser and control-path tests for SFB qdisc parameters like `rehash`, `db`, `limit`, `max`, `target`, `increment`, `decrement`, `penalty_rate`, and `penalty_burst`. Important configuration is that verification keys off detailed printed defaults and modified values, including expected `refcnt 2` in some cases. Integration role: checks that tc round-trips SFB configuration and supports `change` on an existing qdisc. Risks/study notes: refcnt-specific regexes may be fragile across kernel/userland changes; class listing is expected to be empty, so this also encodes that SFB exposes no tc classes.
