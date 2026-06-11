# Research: sources/bcc/tests/python/test_debuginfo.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_debuginfo.py`
- Purpose: tests kernel/user symbol resolution and external debuginfo discovery through GNU debuglink and build-id mechanisms.
- Important symbols/configuration: `TestKSyms`, `Harness`, `TestDebuglink`, `TestBuildid`; `grab_sym()` scans `/proc/kallsyms`; `SymbolCache.resolve()` / `resolve_name()` are the core APIs under test.
- Dependencies: `bcc.SymbolCache`, `bcc.BPF`, `subprocess`, `objcopy`, `strip`, `nm`, `g++`; local `dummy.cc` binary is assumed to exist alongside tests.
- Integration role: exercises BCC symbolization paths used by stack traces, uprobes, and user-space symbol lookup, including stripped binaries with detached debuginfo.
- Risks: mutates `/usr/lib/debug/.build-id/...` in `TestBuildid`; assumes toolchain utilities and permissions. The `mayFail` annotations show known CI instability.
- Study notes: `Harness` isolates the common lifecycle: build dummy, split debuginfo, strip binary, launch process, then resolve mangled and demangled names.
