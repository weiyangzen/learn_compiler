# Research: sources/elfutils/tests/run-debuginfod-find-metadata.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-find-metadata.sh`
Purpose: validates metadata search APIs and CLI output using `jq` and federated upstream/downstream servers. It requires `curl`, `jq`, and `pkg-config json-c libcurl`, then checks `debuginfod-find metadata` for `glob`, `buildid`, and `file` queries, tests `/metadata` web API output, confirms CORS on the downstream server, and verifies incomplete results when one upstream URL is bad. Integration role is structured metadata discovery, not artifact download. Risks: extra tooling requirements are strict, JSON schema is asserted directly, and completeness semantics depend on partial upstream failure.
