# Research: sources/binutils-gdb/gdb/amd64-gnu-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/amd64-gnu-tdep.c`
- Purpose: GNU Hurd x86-64 ABI support, mainly signal trampoline recognition and sigcontext/gregset layout mapping.
- Important symbols: `gnu_sigtramp_code` literal instruction sequence; `amd64_gnu_sigtramp_start` and `amd64_gnu_sigtramp_p` detect the trampoline either by symbol name `"trampoline"` or memory signature; `amd64_gnu_sigcontext_addr` derives `sigcontext` from stack layout; `amd64_gnu_sc_reg_offset` and `amd64_gnu_gregset_reg_offset` define register layout mappings.
- Dependencies: generic amd64 ABI init, glibc and SVR4 solib helpers, memory extraction utilities.
- Integration role: registers `GDB_OSABI_HURD` for amd64, sets sigtramp callbacks and gregset metadata in `i386_gdbarch_tdep`, and enables TLS/module-address support.
- Risks: trampoline matching relies on a fixed code blob and a fixed tail offset from return address; any libc trampoline rewrite could break signal-frame identification.
- Study notes: this is recent code (`Copyright ... 2024-2026`) and comparatively self-contained.
