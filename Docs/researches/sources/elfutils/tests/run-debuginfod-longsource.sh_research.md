# Research: sources/elfutils/tests/run-debuginfod-longsource.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-longsource.sh`
Purpose: regression for very long source paths fetched from archive-backed debuginfod. It indexes `bighello.tar`, triggers a second scan, then downloads both a short source file and a deeply nested long-path header for a known buildid. Integration role is path-length handling in source lookups and extraction. Risk: mostly a smoke test; it does not inspect file contents beyond successful fetch.
