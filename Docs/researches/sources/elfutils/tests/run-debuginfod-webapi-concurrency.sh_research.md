# Research: sources/elfutils/tests/run-debuginfod-webapi-concurrency.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-webapi-concurrency.sh`
- Purpose/integration: stresses debuginfod HTTP lookup concurrency across multiple `-C` settings (`""`, `-C`, `-C10`, `-C100`). For each server configuration it indexes tar archives, launches 64 parallel `curl` requests for the same build ID, and waits on the transfer-byte metric to confirm all `200` responses landed.
- Risks/study notes: highly timing-driven and tied to metrics naming/availability. The final `xfail` notes PR28661 too late to mask earlier failures, so this test intentionally preserves a known flaky failure signature.
