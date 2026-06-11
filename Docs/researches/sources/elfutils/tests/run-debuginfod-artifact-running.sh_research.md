# Research: sources/elfutils/tests/run-debuginfod-artifact-running.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-artifact-running.sh`
Purpose: proves debuginfod can discover artifacts added after startup and that clients fetch executable, debuginfo, and source content correctly, including progress output and post-server cache reuse. Important steps: build `prog`/`prog2`, strip one into `prog.debug`, move them into the scan dir while the server is running, trigger rescans, then use `debuginfod-find` in several modes and inspect verbose/progress logs plus cached headers. Integration role is dynamic indexing plus client UX/caching behavior. Risks: depends on `gcc`, exact verbose strings, and local source-path canonicalization.
