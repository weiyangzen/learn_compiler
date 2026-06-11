# Research: sources/binutils-gdb/gprofng/src/DbeApplication.h

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeApplication.h`
Purpose: declaration of the profiler-specific application wrapper.

Important symbols/configuration: `DbeApplication` extends `Application`; public flags `rdtMode` and `ipcMode`; `initApplication` returns startup status data. Global `theDbeApplication` exposes the singleton.

Dependencies: `Application.h`, forward-declared `Vector`.

Integration role: gives executables a typed entry point that guarantees a `DbeSession` exists.

Risks: exposes mutable mode flags publicly; lifetime is singleton-style via external global.

Study notes: minimal header; most behavior is in the `.cc`.
