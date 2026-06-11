# Research: sources/binutils-gdb/gnulib/import/windows-once.h

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/windows-once.h`
Purpose: declares the Windows once-control structure and API. It is the data contract used by `glwthread_once`.

Important symbols/configuration: `glwthread_once_t` contains `volatile int inited`, `volatile LONG started`, and `CRITICAL_SECTION lock`; `GLWTHREAD_ONCE_INIT` is `{ -1, -1 }`. Exposes `glwthread_once(...)` with C linkage.

Dependencies/integration: depends on `<windows.h>`. Used directly by `windows-once.c` and higher-level gnulib one-time init wrappers.

Risks: the macro initializer leaves the critical section uninitialized until first use, so the state machine in the `.c` file is mandatory. Struct contents are ABI-visible within this backend.

Study notes: simple header; pair it with the `.c` file to understand the three-state `inited` lifecycle.
