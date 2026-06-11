# Research: sources/elfutils/tests/run-debuginfod-federation-sqlite.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-federation-sqlite.sh`
Purpose: another federation scenario, focused on SQLite-backed persistence and clean shutdown behavior. It sets up upstream/downstream servers, exercises `.deb` federation, repeated client lookups, bad API requests, 404 reuse, concurrent requests, explicit groom/scan signals, orderly `SIGINT` shutdown, cache-backed post-shutdown lookup, and greps logs for new-style status lines. Integration role is long-lived database behavior plus federation correctness across restarts and cached clients. Risks: very integration-heavy and failure diagnosis can be difficult because many behaviors are chained.
