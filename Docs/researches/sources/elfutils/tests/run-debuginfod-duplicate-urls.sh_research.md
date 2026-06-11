# Research: sources/elfutils/tests/run-debuginfod-duplicate-urls.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-duplicate-urls.sh`
Purpose: regression for deduplicating repeated server URLs in client configuration. It starts a trivial server, runs `debuginfod-find -vvv` with a `DEBUGINFOD_URLS` list containing duplicates and one dead server, then asserts exactly two “duplicate url” notices. Integration role is client-side query planning and log hygiene. Risk: assertion is based on verbose text content rather than structured state.
