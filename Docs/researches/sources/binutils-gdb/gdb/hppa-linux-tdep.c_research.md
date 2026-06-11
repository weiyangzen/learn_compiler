# Research: sources/binutils-gdb/gdb/hppa-linux-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-linux-tdep.c`
- Purpose: Linux/HPPA OS ABI layer for DWARF register mapping, signal-trampoline unwinding, global-pointer discovery, core regset descriptions, TLS hookup, and shared-library behavior.
- Important symbols: `hppa_dwarf_reg_to_regnum`; `hppa_linux_target_write_pc`; `hppa_linux_sigtramp_find_sigcontext` plus `hppa_linux_sigtramp_frame_unwind`; `hppa_linux_find_global_pointer`; `hppa_linux_gregmap`/`hppa_linux_fpregmap`.
- ABI/configuration: assumes “new-style” `rt_sigreturn` trampolines and recognizes several historical kernel trampoline placements; `.reg` size is `80 * bytes_per_address`, `.reg2` is fixed `64 * 4`; long double is forced to 64-bit IEEE double.
- Dependencies/integration: layers on top of generic HPPA tdep, Linux ABI init, `solib-svr4-linux`, `glibc_skip_solib_resolver`, DWARF2, regset core-note machinery, and ELF dynamic tags.
- Risks: signal-frame recovery is heuristic and explicitly compensates for multiple kernel bugs/versions; fpreg regset mapping is marked `FIXME` as 32-bit-only; GP resolution still fails for unresolved PLT code.
- Study notes: this file is where Linux-specific unwind behavior is added before the generic HPPA unwinders; TLS support is enabled via `svr4_fetch_objfile_link_map`.
