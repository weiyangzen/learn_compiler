# Research: sources/binutils-gdb/gold/ffsll.c

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/ffsll.c`
- Purpose: local fallback implementation of `ffsll(long long)` for hosts lacking libc support; returns 1-based index of the least-significant set bit, or `0` for input `0`.
- Important symbols/configuration: guarded only by build selection outside this file; comment notes GCC may replace `ffsll` with a builtin on supported systems.
- Dependencies: `config.h`, `<string.h>` is included but not used in visible code; exports `extern int ffsll(long long)`.
- Integration role: portability shim for gold/host toolchain support, likely linked only when configure decides libc does not provide `ffsll`.
- Risks: correctness depends on build system avoiding duplicate definitions when system `ffsll` exists; linear bit-scan loop is simple but slower than builtin/CPU instruction paths.
- Study notes: cast to `unsigned long long` avoids sign-propagation issues while shifting signed values.
