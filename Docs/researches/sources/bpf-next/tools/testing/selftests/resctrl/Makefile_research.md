# Research: sources/bpf-next/tools/testing/selftests/resctrl/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/Makefile`
Purpose: builds the `resctrl_tests` executable and exposes local headers to kselftest infrastructure.

Important symbols/configuration: `CFLAGS` adds hardening-ish defaults (`-D_FORTIFY_SOURCE=2`) plus kernel headers and `tools/include`; `TEST_GEN_PROGS := resctrl_tests`; `LOCAL_HDRS += $(wildcard *.h)` ensures header staging.

Dependencies/integration: includes `../lib.mk`; the target is rebuilt when any local `.c` changes via `$(wildcard *.c)`.

Risks: no per-file dependency granularity beyond wildcard rebuild; acceptable for selftests but coarse.

Study notes: the visible resctrl suite is a single binary composed from many C files rather than many standalone tests.
