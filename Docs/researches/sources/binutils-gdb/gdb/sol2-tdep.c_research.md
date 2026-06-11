# Research: sources/binutils-gdb/gdb/sol2-tdep.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/sol2-tdep.c`
- Purpose: Solaris target-dependent ABI helpers, mainly for signal trampolines, shared-library resolver skipping, and Solaris core-file PTID formatting.
- `sol2_pc_in_sigtramp` and `sol2_sigtramp_p` recognize Solaris signal trampoline routines by symbol name (`sigacthandler`, `ucbsigvechandler`, `__sighndlr`).
- `sol2_skip_solib_resolver` detects the Solaris runtime binder symbol `elf_bndr` and, when hit, returns caller PC so stepping can skip past resolver frames.
- `sol2_core_pid_to_str` customizes core-file thread/process display, distinguishing LWPs, fake `<core>` PIDs, and normal process IDs.
- `sol2_init_abi` wires these behaviors into `gdbarch` via `set_gdbarch_skip_solib_resolver` and `set_gdbarch_core_pid_to_str`.
- Dependencies are on frame APIs, minimal-symbol lookup, current program space, and inferior metadata.
- Risk: sigtramp detection is name-based, so stripped binaries or libc changes could affect behavior.
- Study note: this file is small but central to Solaris ABI glue because it plugs directly into architecture hooks rather than the target stack.
