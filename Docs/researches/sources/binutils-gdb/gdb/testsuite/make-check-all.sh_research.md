# Research: sources/binutils-gdb/gdb/testsuite/make-check-all.sh

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/testsuite/make-check-all.sh`
Purpose: orchestration script for running `make check` across many board/test configurations, including remote-host and gdbserver combinations. Important symbols/config: board arrays (`remote_host_boards`, `gdbserver_boards`, `target_boards`, `virtual_boards`), `rtf_for_board`, `maketarget_for_board`, `do_tests`, `parse_args`, and flags like `--host-user`, `--target-user`, `--keep-results`, `--dry-run`. Dependencies: Bash arrays/functions, `make`, `mktemp`, `grep`, `sort`, and standard testsuite artifacts `gdb.sum`/`gdb.log`. Integration: provides a repeatable matrix runner and optionally snapshots logs plus the exact rerun command per configuration. Risks/study notes: behavior is heavily global-state driven (`rtf`, `h`, `b`, `tests`, `tmpdir`), remote board support assumes local user/account setup, and correctness depends on board-specific `RUNTESTFLAGS` names matching DejaGnu expectations.
