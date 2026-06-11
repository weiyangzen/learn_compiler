# Research: sources/elfutils/tests/run-debuginfod-sizetime.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-sizetime.sh`
- Purpose/integration: verifies client-side `DEBUGINFOD_MAXSIZE` and `DEBUGINFOD_MAXTIME` limits against a local server. It builds and strips a small ELF, extracts its build ID, then checks that oversized or over-time downloads are rejected and do not populate `DEBUGINFOD_CACHE_PATH`.
- Risks/study notes: validation is mostly log-based (`grep` in client/server logs) rather than explicit HTTP-code assertions. The `MAXTIME` branch is timing-sensitive and only indirectly proves timeout behavior by observing absent cache files.
