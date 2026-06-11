# Research: sources/binutils-gdb/gdb/amdgpu-tdep.c

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/amdgpu-tdep.c`
- Builds the AMDGPU `gdbarch` almost entirely from `amd-dbgapi` runtime metadata: registers, classes/reggroups, DWARF mappings, breakpoint encoding, disassembly, and architecture support checks.
- Key visible mechanisms are the overloaded `is_amdgpu_arch`, lazy `amdgpu_register_type`, `amdgpu_register_name` filtering based on current GPU wave, `amdgpu_dwarf_reg_to_regnum`, and `print_insn_amdgpu`.
- A substantial subsystem parses `AMD_DBGAPI_REGISTER_INFO_TYPE` strings into an internal type AST (`amd_dbgapi_register_type_*` hierarchy), then converts that into GDB `type *`; it supports integers, floats, doubles, vectors, code pointers, flags bitfields, and enums, with selftests covering flags/enums and vectors.
- Frame handling is intentionally minimal: `amdgpu_frame_unwind` mostly passes registers through unchanged and only gives inline frames synthetic IDs; full unwind fidelity is expected from DWARF2 when present.
- Integration depends heavily on `amd-dbgapi-target.h`, `amd-dbgapi` C API calls, GDB reggroups, producer detection for LLVM prologue skipping, and disassembler symbolization callbacks.
- Risks/study notes: `amdgpu_return_value_as_value` is a hard `gdb_assert_not_reached`, so inferior function return handling is not implemented here; many architecture-init paths abort on amd-dbgapi metadata failures; and non-wave contexts intentionally return empty register names to avoid duplicate-name breakage, which is correct but surprising during generic inspection.
