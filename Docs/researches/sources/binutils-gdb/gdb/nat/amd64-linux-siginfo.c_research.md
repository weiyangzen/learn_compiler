# Research: sources/binutils-gdb/gdb/nat/amd64-linux-siginfo.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/amd64-linux-siginfo.c`
- Purpose: converts `siginfo_t` between native amd64 ptrace layout and inferior-visible 32-bit or x32-compatible layouts.
- Important symbols/configuration: fixed `GDB_SI_SIZE` of 128 bytes; custom structs `nat_siginfo_t`, `compat_siginfo_t`, `compat_x32_siginfo_t`; field alias macros `cpt_si_*`; conversion routines `compat_siginfo_from_siginfo`, `siginfo_from_compat_siginfo`, `compat_x32_siginfo_from_siginfo`, `siginfo_from_compat_x32_siginfo`; dispatcher `amd64_linux_siginfo_fixup_common`.
- Dependencies/integration: depends on `<signal.h>` and `amd64-linux-siginfo.h`; assumes ptrace returns `nat_siginfo_t` unless GDB itself is built as x32 (`__ILP32__`).
- Risks/study notes: layout correctness is enforced with `static_assert`s. Signal-code-specific copying is selective; fields like `SEGV_BNDERR` bounds exist only for the native/compat path, not x32. The code uses raw `memcpy`/`memset`, so struct packing/alignment is part of the ABI contract.
