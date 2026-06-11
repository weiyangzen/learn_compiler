# Research: sources/bpf-next/arch/s390/boot/alternative.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/alternative.c`
- Purpose: boot-time wrapper around the regular s390 alternatives implementation, adding early-debug command-line parsing.
- Important symbols: includes `../kernel/alternative.c` directly; `alt_debug_setup()` parses `debug-alternative=` syntax into facility/feature/spec debug masks via `alt_debug_all()`, `alt_debug_modify()`, and `alt_debug_parse()`.
- Dependencies: the real alternatives logic lives in the included kernel file; this boot file provides the `a_debug` hook via `boot_debug`.
- Integration/risk/study notes: only the debug-control surface is visible here; parsing supports ranges and negation, which is useful for targeted bring-up when alternative patching misbehaves.
