# Research: sources/bpf-next/lib/test_fortify/Makefile

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/Makefile`
- Purpose: Kbuild recipe for compile-time FORTIFY negative tests, generating per-case `.log` files and aggregating them into `test_fortify.log`.
- Important symbols/config: `ccflags-y := $(call cc-disable-warning,fortify-source)`, `cmd_test_fortify`, pattern rule for `$(obj)/%.log`, `logs = ... $(wildcard $(src)/*-*.c)`, `always-y += test_fortify.log`, `KASAN_SANITIZE := y`.
- Dependencies/config: drives `test_fortify.sh`, compiler, `nm`, and Kbuild’s `if_changed_dep`.
- Integration role: build-time harness that expects the companion C files to fail or emit specific fortify diagnostics.
- Risks/study notes: `KASAN_SANITIZE := y` is a compatibility workaround because some arches otherwise define `__NO_FORTIFY`; test enumeration is filename-driven.
