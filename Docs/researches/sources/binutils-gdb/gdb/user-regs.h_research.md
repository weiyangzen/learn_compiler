# Research: sources/binutils-gdb/gdb/user-regs.h

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/user-regs.h`
- Purpose: declares the public interface for builtin and architecture-specific user registers.
- Important symbols: `user_reg_map_name_to_regnum`, `user_reg_map_regnum_to_name`, `user_reg_read_ftype`, `value_of_user_reg`, `user_reg_add_builtin`, `user_reg_add`.
- Dependencies: forward declarations for `frame_info_ptr`, `gdbarch`, and `struct value`; relies on `std::string_view` in the visible API.
- Integration role: defines the extension points by which core code or architectures register synthetic per-frame registers and retrieve them later.
- Risks/study notes: header comments explicitly describe these registers as outside the normal architectural register-number range and effectively read-only in current design.
