# Research: sources/bpf-next/tools/testing/selftests/gpio/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/Makefile`
Purpose: build/install rules for GPIO selftests.

Important symbols/configuration: shell test scripts in `TEST_PROGS`, one support script in `TEST_FILES`, compiled helpers in `TEST_GEN_PROGS_EXTENDED`, standard `-O2 -g -Wall $(KHDR_INCLUDES)`.

Dependencies: `../lib.mk`.

Integration role: only exposes the manifest of GPIO selftests in this subset; source for the binaries/scripts is not included here.

Risks: none visible beyond standard kselftest build dependencies.

Study notes: in this work item it functions mainly as an inventory file, not behavior-bearing code.
