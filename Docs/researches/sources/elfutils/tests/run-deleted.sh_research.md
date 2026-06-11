# Research: sources/elfutils/tests/run-deleted.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-deleted.sh`
- Purpose/integration: tests unwinding a live process after its executable and side library have been deleted. It launches `deleted`, removes on-disk files, runs `stack -p $pid`, then checks the backtrace still reaches `main` and usually `libfunc`.
- Risks/study notes: timing-sensitive (`sleep 1`) and platform-specific, with explicit unsupported-OS exit `77` and a PPC64 exception because function naming can depend on unavailable section headers. Helper behavior comes from unavailable `backtrace-subr.sh`.
