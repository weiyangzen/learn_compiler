## `sources/binutils-gdb/opcodes/i386-dis.c`

- **Purpose:** Table-driven i386/x86-64 disassembler backend for GNU `opcodes`/GDB. This chunk contains the core decode state, prefix/VEX/EVEX parsing, mnemonic/operand selection, syntax formatting, and a very large portion of the opcode tables for legacy, SSE, AVX, XOP, EVEX, APX/REX2, and x87.

- **Important symbols and configuration:**
  - `struct instr_info` is the central per-instruction decode state: address mode, prefix flags, REX/REX2/VEX/EVEX fields, ModRM/SIB, output buffers, operand metadata, syntax mode, and ISA flavor (`amd64` vs `intel64`).
  - `struct dis_private` caches fetched instruction bytes (`the_buffer`) and tracks read progress for bounded decode.
  - `fetch_code`, `fetch_modrm`, `fetch_error` implement safe staged byte loading through `disassemble_info` callbacks.
  - `ckprefix` scans legacy prefixes plus `REX`/`REX2`, records ordering, and rejects bogus combinations; `prefix_name` maps encoded/virtual prefixes to printed names.
  - `print_insn` is the main entry point used by `print_insn_i386[_att|_intel]`. It parses options from `info->disassembler_options`, decodes one instruction, formats operands, emits style-aware text, and fills branch metadata in `disassemble_info`.
  - `get_valid_dis386` is the recursive dispatcher that walks the decode tables (`reg_table`, `mod_table`, `rm_table`, `prefix_table`, `x86_64_table`, `three_byte_table`, `xop_table`, `vex_table`, `vex_len_table`, `vex_w_table`, plus EVEX-generated tables).
  - `i386_dis_printf`, `oappend`, `oappend_register` handle styled output, including embedded style markers in generated strings.
  - `onebyte_has_modrm` / `twobyte_has_modrm` are correctness-critical fast paths that decide whether ModRM must be fetched before table refinement.
  - Large static tables (`dis386`, `dis386_twobyte`, `prefix_table`, `three_byte_table`, etc.) encode instruction selection declaratively via `struct dis386 { name, op[], prefix_requirement }` and operand handler callbacks like `OP_E`, `OP_G`, `OP_VEX`, fixup handlers, and special sentinels such as `USE_PREFIX_TABLE`.

- **Dependencies visible here:**
  - External headers: `disassemble.h`, `opcode/i386.h`, `opintl.h`, `libiberty.h`, `safe-ctype.h`, `sysdep.h`.
  - Strong runtime dependency on `disassemble_info` callbacks: `read_memory_func`, `memory_error_func`, `fprintf_styled_func`, `print_address_func`.
  - Generated/auxiliary decode fragments included inline: `i386-dis-evex-reg.h`, `i386-dis-evex-prefix.h`, `i386-dis-evex-x86-64.h`, `i386-dis-evex.h`, `i386-dis-evex-len.h`, `i386-dis-evex-w.h`, `i386-dis-evex-mod.h`.
  - Uses BFD types like `bfd_vma` and machine flags from `info->mach`.

- **Integration role:**
  - This file is the decode/formatting engine behind x86 disassembly in GNU tooling.
  - It bridges raw instruction bytes to human-readable assembly in both AT&T and Intel syntaxes, while also reporting semantic metadata such as branch targets and instruction class.
  - The design is split between generic control flow (`print_insn`, `get_valid_dis386`, prefix parsing) and ISA-extension data tables, which lets new encodings be added mostly by table growth plus operand/fixup helpers.

- **Risks and maintenance hotspots:**
  - Decode correctness is tightly coupled to table consistency. If an opcode’s ModRM behavior changes but `onebyte_has_modrm`/`twobyte_has_modrm` are not updated, `MODRM_CHECK` comments indicate stale-field bugs or aborts can result.
  - Prefix handling is subtle: legacy prefixes, mandatory SIMD prefixes, VEX implicit prefixes, EVEX promotion rules, REX/REX2 legality, and “unused must be all-ones” checks all interact. Small changes can silently misdecode or over-report `(bad)`.
  - Recursive table dispatch in `get_valid_dis386` depends on many encoded invariants (`USE_*` sentinels, table widths, `vindex` selection). Misaligned enum/table edits are high-risk.
  - Output generation mixes semantic decode with syntax-specific mnemonic macros (`putop` contract) and operand postprocessing; regressions can appear as formatting-only bugs even when decode is right.
  - The file uses many magic indexes/enums and partial generated tables, so review/debugging requires cross-checking both this file and included fragments.

- **Study notes:**
  - Start with the execution path `print_insn -> ckprefix -> table selection -> get_valid_dis386 -> operand callbacks`.
  - Treat `struct dis386` as the schema for the whole decoder: table entries either name a concrete mnemonic or redirect into another table.
  - Separate three concerns while reading: byte fetch/state mutation, table-based opcode selection, and final syntax rendering.
  - EVEX/APX support is layered onto older VEX machinery; the `evex_type`, `vex.*` fields, and `PREFIX_REX2_ILLEGAL` checks show how newer encodings are retrofitted into the same pipeline.
  - The x87 area at the end of the chunk is a parallel mini-decoder using `float_mem`, `float_reg`, and `fgrps`, distinct from the main integer/SIMD tables.
