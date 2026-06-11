# Research: sources/binutils-gdb/opcodes/nfp-dis.c

Source group: `group-000571-f6d3713cca41`
Grouped report: `Docs/researches/groups/group-000571-f6d3713cca41_research.md`

## `sources/binutils-gdb/opcodes/nfp-dis.c`
- Purpose: NFP (Netronome Flow Processor) disassembler backend for `objdump`/libopcodes. It decodes 64-bit ME v2.7 (`E_NFP_MACH_3200`) and ME v2.8 (`E_NFP_MACH_6000`) instructions into textual assembly, including command, ALU, immediate, branch, CSR, and multiply forms.
- Important symbols/configuration:
  - Bit helpers `_BTST`, `_BF`, `_BFS` drive nearly all field extraction.
  - `nfp_priv_mecfg`, `nfp_priv_data`, `nfp_opts` hold per-ME config and disassembler options.
  - Large static tables map encoded values to mnemonics and CSR names: `nfp_me27_28_alu_op`, `nfp_me27_28_mecsrs`, `nfp_me27_mnemonics`, `nfp_me28_mnemonics`, branch/state name tables.
  - `print_insn_nfp` is the public entry point; `_print_instrs` does dispatch by machine and instruction class.
  - ELF-driven config initialization comes from `init_nfp3200_priv`, `init_nfp6000_priv`, and `init_nfp6000_mecsr_sec`, which read NFP-specific sections to infer context mode, third-party address width, and SCS count.
  - `-M` options are parsed by `parse_disassembler_options`: `no-pc`, `ctx4`, `ctx8`.
- Dependencies:
  - Generic disassembly/BFD infrastructure: `disassemble.h`, `bfd.h`, `elf-bfd.h`, callbacks in `disassemble_info`.
  - NFP ABI/encoding headers: `elf/nfp.h`, `opcode/nfp.h`.
  - i18n via `opintl.h`; utility macros from `libiberty.h`.
- Integration role:
  - Sits at the boundary between raw instruction words and user-visible disassembly.
  - Uses section metadata to make decoding more accurate than a pure bit-pattern decoder, especially for context count and local memory interpretation.
  - Returns `8` on successful decode of one 64-bit instruction; error paths emit `# ERROR` but may still advance by 8 bytes for recoverable issues.
- Risks:
  - `nfp_me27_print_alu` incorrectly calls `nfp_me27_28_print_alu_shf` instead of `nfp_me27_28_print_alu`; visible behavior suggests ME27 ALU decode may be wrong.
  - Heavy dependence on magic numeric bit positions means silent decode drift if ISA docs change.
  - Some config loading assumptions are strict; malformed section metadata can stop disassembly.
  - Static mnemonic tables include `NULL` holes and typo-like spellings (`enueue_tail`, `tes_and_sub_imm`), so output quality depends on table correctness.
- Study notes:
  - The file is structured as shared ME27/28 helpers plus thin version-specific wrappers.
  - Operand printers (`nfp_me_print_opnd10`, `nfp_me_print_opnd8`) are the core abstraction; most higher-level printers compose them.
  - Command decoding is table-driven after translating `tgtcmd` into `(cpp_target, cpp_action, token, len)` and using `bsearch`.
