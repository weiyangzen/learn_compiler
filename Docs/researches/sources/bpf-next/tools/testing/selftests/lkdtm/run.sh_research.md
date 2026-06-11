# Research: sources/bpf-next/tools/testing/selftests/lkdtm/run.sh

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lkdtm/run.sh`
Purpose: generic runtime wrapper for one LKDTM crash/probe test.

Important symbols/configuration: debugfs paths `TRIGGER` and `CLEAR_ONCE`; derives test name from script basename; parses expected success text or `repeat:` prefix from `tests.txt`; saves baseline `dmesg`, triggers crash action via `cat > "$TRIGGER"`, diffs new log content, and classifies pass/fail/skip.

Dependencies: LKDTM debugfs interface, `dmesg`, `comm`, `grep`, `cut`, `mktemp`, root/write access.

Integration role: runtime engine behind make-generated per-test wrappers.

Risks: fragile against noisy concurrent kernel logs; assumes `tests.txt` uniquely matches `^#?name\b`; `comm --nocheck-order` diffing `dmesg` snapshots is approximate, not event-ID based.

Study notes: uses `cat` instead of shell redirection directly so signal delivery from the kernel hits the subprocess, not the shell script.
