# Research: sources/elfutils/tests/run-debuginfod-federation-link.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-federation-link.sh`
Purpose: federation test where an upstream server cannot follow symlinks (`-U`) and a downstream server can for `L` only (`-L L`) while federating to upstream via `DEBUGINFOD_URLS`. It also exercises `.deb/.ddeb` indexing, forwarded headers (`User-Agent`, `X-Forwarded-For`), scheme-free URLs, parallel client queries, and symlink-resolution differences between the two servers. Integration role is debuginfod multi-server routing plus policy differences across tiers. Risks: large environmental surface, optional `bsdtar`, and multiple behaviors bundled into one script.
