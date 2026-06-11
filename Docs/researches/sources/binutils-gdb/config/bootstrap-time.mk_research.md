# Research: sources/binutils-gdb/config/bootstrap-time.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-time.mk`
Purpose: log compiler timing during bootstrap.

Important symbols/configuration: appends `-time=$(shell pwd)/time.log` to `BOOT_CFLAGS` and `TFLAGS`. Dependencies: compiler support for `-time=...`. Integration role: lightweight instrumentation include. Risks/study notes: assumes a GCC-style timing flag; writes into build-directory `time.log`.
