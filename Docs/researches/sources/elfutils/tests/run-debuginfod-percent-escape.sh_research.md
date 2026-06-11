# Research: sources/elfutils/tests/run-debuginfod-percent-escape.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-percent-escape.sh`
Purpose: regression for percent-encoding special characters in source-path URLs. It builds a file with `+`, `$`, `#`, and `^` in the name, indexes it, invokes `debuginfod-find -vvv source ...`, and greps verbose output for the expected encoded path fragment `F/p%2B%2Br%24%23o%5E%5Eg.c`. Integration role is correct URL escaping between client and server. Risk: assertion is log-text based and uses special-character shell quoting heavily.
