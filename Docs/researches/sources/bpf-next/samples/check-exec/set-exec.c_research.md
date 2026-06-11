# Research: sources/bpf-next/samples/check-exec/set-exec.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/check-exec/set-exec.c`
- Purpose: helper that sets one or both exec-restriction securebits and then `execvpe()`s a target command.
- Key pieces: parses `-f` for `SECBIT_EXEC_RESTRICT_FILE` and `-i` for `SECBIT_EXEC_DENY_INTERACTIVE`, always locking the chosen bit; compares current vs desired securebits via `prctl()`, sets them if needed, and then executes the remaining argv.
- Integration/risk/study notes: intended to wrap `inc` or shell invocations in the check-exec samples; once locked, the securebits cannot be relaxed in the same process tree; error messages explicitly hint when the running kernel lacks support.
