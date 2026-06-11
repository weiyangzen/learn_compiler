# Research: sources/elfutils/tests/run-debuginfod-archive-groom.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-archive-groom.sh`
Purpose: large end-to-end test of archive ingestion, source-reference extraction, and stale-artifact grooming. Key flow: start debuginfod, build a local test binary, import RPM/TAR trees, trigger rescans with `SIGUSR1`, compute expected source ref counts by unpacking RPMs and using `readelf --debug-dump=decodedline`, then delete a subtree and verify groomed-out buildids disappear while others remain fetchable. Integration role is exercising the debuginfod database lifecycle from indexing through deletion. Risks: depends on many external tools (`rpm2cpio`, `cpio`, `curl`, `ps`, `gcc`), metric stability, and archive corpus contents.
