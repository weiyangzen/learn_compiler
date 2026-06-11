# Research: sources/binutils-gdb/opcodes/rl78-dis.c

Source group: `group-000575-9d07f30c0198`
Grouped report: `Docs/researches/groups/group-000575-9d07f30c0198_research.md`

## `sources/binutils-gdb/opcodes/rl78-dis.c`
- Purpose: RL78 disassembler frontend that reads target bytes from BFD/disassembler callbacks, invokes `rl78_decode_opcode()`, and renders the resulting syntax template plus operands into final assembly text.
- Important symbols: `rl78_get_byte()` bridges decoder byte fetches to `disassemble_info->read_memory_func`; `print_insn_rl78_common()` is the main formatter; `print_insn_rl78*()` wrappers select ISA variants; `rl78_get_disassembler()` chooses the correct wrapper from ELF `e_flags`.
- Dependencies: uses `bfd.h`, `elf-bfd.h`, `disassemble.h`, `elf/rl78.h`, and `opcode/rl78.h`. It depends on decoder-populated fields such as `syntax`, `id`, `size`, `flags`, `op[]`, `use_es`, and operand kinds.
- Formatting model: `opcode.syntax` is a mini template language. Modifiers include `%x` hex, `%!` far-address marker, `%e` ES prefix emission, `%a` print as address, `%s` SFR-aware naming, and `%c` condition-name lookup; `%0` and `%1` select operands. This keeps textual assembly syntax centralized in the decoder table.
- Integration role: this file is the consumer of decoded semantic structure and the public disassembler entrypoint used by objdump/opcodes. `rl78_get_disassembler()` ties binary ELF metadata to ISA-aware disassembly, so the same decoder/printer pair can emit G10/G13/G14-specific mnemonics.
- Error handling: memory read failures call `memory_error_func` and escape via `OPCODES_SIGLONGJMP`; `print_insn_rl78_common()` returns `-1` on bailout. This avoids threading explicit error returns through the decoder callback path.
- Notable behavior: special register/address pretty-printing is reconstructed from raw addresses (`psw`, `sp`, `spl`, `sph`, `cs`, `es`, `pmc`, `mem`); indirect operands on `B/C/BC` print as displacement-indexed form, while others print bracketed register syntax; `do_es` can shift displayed address space for non-`use_es` operands.
- Risks: `dis->private_data` is overwritten with a stack `struct private`, so callers must not expect persistent private state across this call; formatting correctness depends on magic addresses matching decoder conventions exactly; unsupported/unknown operand types degrade to `???line.operand`, which is useful for developers but poor for end users; `setjmp`/`longjmp` control flow can complicate debugging and resource management if this code is extended.
- Study notes: start here if you want to understand emitted assembly spelling. The decoder defines structure; this file defines presentation policy, ISA dispatch, and the syntax placeholder interpreter.
