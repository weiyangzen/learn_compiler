# Research: sources/elfutils/tests/backtrace-child.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/backtrace-child.c`
- Purpose: helper executable for live/core backtrace tests; creates controlled thread/signal/ptrace/core-dump scenarios to exercise unwinding edge cases.
- Important symbols: `sigusr2`, `stdarg`, `backtracegen`, `start`; flags `--ptraceme` and `--gencore`; `NOINLINE_NOCLONE`/`NORETURN` attributes preserve stack shape; optional but disabled `RAISE_JMP_PATCHING`.
- Dependencies: Linux-only path uses `pthread`, `ptrace`, signals, abort/core behavior.
- Integration role: generates tricky unwind states for higher-level `backtrace` test drivers and shell harnesses.
- Risks: architecture/ABI sensitive by design; comments note prior fragility around `raise()` CFA differences; relies on optimization suppression to preserve testable frames.
- Study notes: this file is a fixture generator, not the unwinder itself. Read it together with `backtrace-subr.sh` and the parent backtrace tests.
