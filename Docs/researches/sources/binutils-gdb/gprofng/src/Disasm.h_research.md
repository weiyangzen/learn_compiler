# Research: sources/binutils-gdb/gprofng/src/Disasm.h

Source group: `group-000466-5a4ce8440853`
Grouped report: `Docs/researches/groups/group-000466-5a4ce8440853_research.md`

## `sources/binutils-gdb/gprofng/src/Disasm.h`
- **Purpose:** Declares the `Disasm` wrapper class around libopcodes disassembly.
- **Important symbols/configuration:** Constructor takes `Platform_t` and optional `Stabs*`; public methods include `get_disasm`, `set_img_name`, `set_addr_end`, `set_hex_visible`, `map_PC_to_func`, and `get_funcname_in_plt`.
- **Dependencies:** `disassemble.h`, forward declarations for `Data_window`, `Stabs`, `StringBuilder`, `Function`, and `Platform_t`.
- **Integration role:** Header consumed by any gprofng component that needs instruction text for real functions or dynamic functions.
- **Risks:** `get_disasm_hndl()` and `get_instr_size()` are declared here but not implemented in the visible `.cc`, so their behavior depends on unseen code or dead declarations.
- **Study notes:** `inst_addr` and `dis_str` are intentionally public-ish working state used by libopcodes callbacks.
