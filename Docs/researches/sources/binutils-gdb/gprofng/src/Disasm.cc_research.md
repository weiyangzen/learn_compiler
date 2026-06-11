# Research: sources/binutils-gdb/gprofng/src/Disasm.cc

Source group: `group-000466-5a4ce8440853`
Grouped report: `Docs/researches/groups/group-000466-5a4ce8440853_research.md`

## `sources/binutils-gdb/gprofng/src/Disasm.cc`
- **Purpose:** Wraps GNU binutils disassembly APIs to format instructions, addresses, hex bytes, and symbolic branch/call targets for gprofng.
- **Important symbols/configuration:** `Disasm::disasm_open()`, `get_disasm()`, `print_address_func()`, `read_memory_func()`, `MAX_DISASM_STR = 2048`, `hex_visible`, `addr_fmt`, and `need_swap_endian`.
- **Dependencies:** binutils disassembler interfaces (`disassemble.h`, `dis-asm.h`, `demangle.h`), plus gprofng `DbeSession`, `Elf`, `Stabs`, `Function`, `StringBuilder`, and `Data_window`.
- **Integration role:** Supplies formatted disassembly text and symbol resolution for source/disassembly views and likely report output.
- **Risks:** Endianness setup in `disasm_open()` is odd: `dis_info.endian` is assigned big, then little, then unknown unconditionally before target init. Architecture setup is explicit for AArch64/x86-64 but leaves several platforms as `bfd_arch_unknown`. Disassembly is capped to a local 2 KB buffer. `symbol_at_address_func()` always returns `NULL`, limiting symbol help from libopcodes.
- **Study notes:** The important integration points are `print_address_func()` for branch target prettification and `map_PC_to_func()` / `get_funcname_in_plt()` for gprofng-specific symbol naming.
