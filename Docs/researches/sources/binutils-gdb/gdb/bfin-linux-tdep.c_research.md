# Research: sources/binutils-gdb/gdb/bfin-linux-tdep.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/bfin-linux-tdep.c`
- Purpose: Linux OSABI layer for Blackfin, mainly signal-frame unwinding and syscall support.
- Important symbols: `bfin_linux_sigcontext_reg_offset` maps GDB register numbers to `sigcontext` slots; `bfin_linux_sigframe_init` populates a `trad_frame_cache`; `bfin_linux_get_syscall_number` reads `%p0`; `bfin_linux_init_abi` installs tramp unwinder and syscall XML.
- Dependencies: generic Linux ABI init, tramp/trad frame infrastructure, regcache helpers, `xml-syscall.h`, and `bfin-tdep.h`.
- Integration role: plugs Linux-specific unwinding and `catch syscall` behavior into the generic Blackfin architecture.
- Risks: `SIGCONTEXT_OFFSET` and register offsets are hardcoded from kernel headers; any ABI drift would break unwinding. Some registers are intentionally unmapped with `-1`.
- Study notes: this file is a thin adapter; most core architecture behavior is in `bfin-tdep.c`.
