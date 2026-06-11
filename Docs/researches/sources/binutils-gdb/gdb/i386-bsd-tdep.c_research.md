# Research: sources/binutils-gdb/gdb/i386-bsd-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/i386-bsd-tdep.c`
- Purpose: BSD/i386 ABI overlay for sigtramp/sigcontext interpretation.
- Important symbols: `i386bsd_sigcontext_addr` computes the saved `sigcontext *` from `ESP`; `i386bsd_sc_reg_offset[]` maps BSD `sigcontext` slots to GDB registers; `i386bsd_init_abi` installs sigtramp bounds and offsets into `i386_gdbarch_tdep`.
- ABI/configuration: hardcodes traditional BSD sigtramp range `0xfdbfdfc0..0xfdbfe000`; only a subset of registers have known sigcontext offsets in this layout.
- Dependencies/integration: plugs into generic `i386-tdep` through `i386_gdbarch_tdep` fields.
- Risks: sigtramp range and offset map are ABI-specific and intentionally sparse; unsupported registers remain `-1`.
- Study notes: the file is very small because most i386 behavior is inherited from generic i386 code; this only teaches GDB how BSD signal frames look.
