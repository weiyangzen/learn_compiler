# Research: sources/binutils-gdb/opcodes/wasm32-dis.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/wasm32-dis.c`
- Purpose: WebAssembly disassembler that maps 1-byte opcodes to semantic classes and decodes trailing immediates such as LEB128 integers, block types, loads/stores, calls, locals, and floating constants.
- Important symbols: `enum wasm_class`, `struct wasm32_private_data`, `wasm32_opcodes[]` via `opcode/wasm.h`, `disassemble_init_wasm32`, `wasm_read_leb128`, `read_f32`, `read_f64`, and `print_insn_wasm32`; supported `-M` options are `registers` and `globals`.
- Dependencies/config: uses `disassemble_info`, BFD/ELF symbol structures, `floatformat` helpers, `safe-ctype`, and WebAssembly ELF section naming conventions through `section_prefix`.
- Integration role, risks, study notes: disassembler state is installed in `info->private_data`, but initialization uses a `static struct wasm32_private_data`, so option state is shared across users of the process; call targets are symbol-filtered by temporary `section_prefix`; LEB128 overflow/incomplete-number handling is explicit and conservative, and invalid block type values or truncated immediates hard-fail with `-1`.
