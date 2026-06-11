# Research: sources/elfutils/tests/run-debuginfod-negative-cache.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-negative-cache.sh`
Purpose: tests negative-result caching for missing debuginfo. It queries an invalid buildid, checks that an empty cache file is created, confirms a second query does not increase the server’s 404 transfer-bytes metric, then expires `cache_miss_s` and verifies the metric increments on the next retry. Integration role is avoiding redundant failing network traffic. Risk: depends on precise cache-file naming and metrics semantics.
