## `sources/binutils-gdb/opcodes/pru-dis.c`
Purpose: PRU target disassembler entrypoint and operand printer for GNU `opcodes`. It reads one 32-bit little-endian PRU instruction, resolves it against `pru_opcodes`, formats operands from the opcode’s arg template, and fills `disassemble_info` metadata such as branch/data classification.

Important symbols/configuration:
- `INSNLEN`: fixed PRU instruction width of 4 bytes.
- `pru_find_opcode(unsigned long opcode)`: linear scan over `pru_opcodes`; prefers `PRU_INSN_MACRO` aliases over real instructions, but explicitly ignores `PRU_INSN_LDI32` during matching.
- `pru_print_insn_arg_indreg` / `pru_print_insn_arg_reg`: register/subregister formatting via `pru_regs`, including indirect/postinc/predec modes.
- `pru_print_insn_arg(...)`: decodes operand template characters like `d/s/b/j/o/l/m/...` using `GET_INSN_FIELD`, `GET_BROFF_SIGNED`, `GET_BURSTLEN`, etc.
- `pru_disassemble(...)`: sets `disassemble_info` fields, prints mnemonic plus arguments, falls back to raw hex for unknown instructions.
- `print_insn_pru(...)`: public hook; fetches memory via `read_memory_func`, decodes with `bfd_getl32`, reports read failures through `memory_error_func`.

Dependencies:
- `opcode/pru.h` provides opcode table declarations, register table declarations, field extractors, selector constants, and mode constants.
- `disassemble.h` supplies `disassemble_info` callbacks and metadata fields.
- `bfd_getl32` from BFD handles endian-aware fetch.
- Optional ELF headers are included behind `!EMBEDDED_ENV`, but unused in the visible body.

Integration role:
- This is the PRU-specific runtime formatter paired with the table data in `pru-opc.c`.
- It relies on arg strings embedded in opcode definitions; operand semantics are therefore table-driven, not hardcoded per mnemonic.
- Address printing uses `print_address_func`, including PRU-specific “text offset” handling for `j` operands so labels remain meaningful across PMEM/DMEM-style address spaces.

Risks:
- `pru_find_opcode` is O(`NUMOPCODES`) for every instruction; acceptable for small tables, but strictly table-scan based.
- Macro preference can hide the underlying canonical encoding in disassembly output.
- Operand decoding is stringly typed: mismatches between `op->args` and field macros silently misrender output.
- `assert` guards register indexing only in non-`NDEBUG` builds.
- Unknown operand chars print `"unknown"` rather than failing loudly, which can mask table drift.

Study notes:
- The `j` case is the most target-specific formatting logic; it synthesizes a printable address from `IMM16 * 4` plus a high address region derived from `address`.
- `o` and `O` show two branch-offset encodings: signed quick-branch vs loop-relative jump offset.
- `l` and `n` show PRU’s mixed immediate/register bytecount encoding (`r0.bN` fallback).

## `sources/binutils-gdb/opcodes/pru-opc.c`
Purpose: Static PRU register-name table and opcode-definition table shared by the assembler and disassembler. This file is declarative: it maps encodings to mnemonics, operand templates, ISA revision tags, masks/matches, and overflow policies.

Important symbols/configuration:
- `DECLARE_REG(name, index)`: expands each architectural register into 8 selectable views: `.b0-.b3`, `.w0-.w2`, and full register.
- `pru_regs[]`: register naming table; includes ABI-like aliases `sp`, `ra`, `fp` plus alternate raw names `r2/r3/r4`.
- `pru_num_regs`: exported register count used by disassembly assertions/indexing.
- `pru_opcodes[]`: master opcode table. Entries encode:
  - mnemonic string
  - revision gate like `REV_V1`..`REV_V4`
  - instruction id like `prui_add`
  - operand template string such as `"d,s,b"`
  - `match`/`mask` constants
  - flags like `PRU_INSN_MACRO`, `PRU_INSN_LDI32`
  - overflow handler symbol
- `DECLARE_FORMAT1_OPCODE`: macro to compact arithmetic/logical format-1 opcode declarations.
- `bfd_pru_num_opcodes`: exported table size.

Dependencies:
- `opcode/pru.h` defines `struct pru_reg`, `struct pru_opcode`, all `OP_MATCH_*`, `OP_MASK_*`, shift constants, revision constants, and overflow handler identifiers.
- The disassembler in `pru-dis.c` consumes `pru_regs`, `pru_num_regs`, and `pru_opcodes`.

Integration role:
- Central source of truth for PRU instruction syntax and matching.
- Macro entries like `nop`, `mov`, `ret`, `call`, `fill`, `zero` are deliberately exposed to the disassembler because `pru_find_opcode` prefers `PRU_INSN_MACRO`.
- The special `ldi32` entry is flagged `PRU_INSN_LDI32`; visible disassembly code explicitly skips it during normal opcode matching, implying it is assembler-oriented or requires multi-insn treatment elsewhere.

Risks:
- Table correctness is critical; mask/match overlap or arg-string mistakes directly affect both assembly and disassembly.
- Alias-heavy register table means multiple textual names map to the same encoded register, so printed output depends on table order and selector indexing assumptions.
- The revision tags are stored but not enforced in the visible PRU disassembler code; version filtering may happen elsewhere, but it is not visible here.
- Macro encodings hardcode default operand bits; changes to instruction field layout must update these literals carefully.

Study notes:
- Operand template letters here correspond directly to switch cases in `pru_print_insn_arg`.
- `nop` is encoded as a fully specified `or` of zero registers; `mov` is an `or` with zero immediate and `IO` set.
- Load/store and transfer instructions (`lbbo/sbbo/lbco/sbco/xin/xout/...`) demonstrate how non-arithmetic formats are still normalized into the same table schema.

## `sources/binutils-gdb/opcodes/riscv-dis.c`
Purpose: Full RISC-V disassembler implementation for GNU `opcodes`, including option parsing, styled operand rendering, architecture/priv-spec awareness, mapping-symbol-based code-vs-data selection, partial-read fallback, and dynamic help text for `-M` disassembler options.

Important symbols/configuration:
- `struct riscv_private_data`: per-disassembly-session state. Key fields:
  - address reconstruction state: `gp`, `hi_addr[]`, `print_addr`, `to_print_addr`
  - ISA/spec state: `xlen`, `default_isa_spec`, `default_priv_spec`, `riscv_rps_dis`, `default_arch`
  - mapping-symbol cache: `last_map_symbol`, `last_map_symbol_boundary`, `last_map_state`, `last_map_section`
  - formatting state: GPR/FPR name tables, `no_aliases`, `all_ext`
- Option handling:
  - `set_default_riscv_dis_options`
  - `parse_riscv_dis_option_without_args`: `no-aliases`, `numeric`, `max`
  - `parse_riscv_dis_option`: currently only `priv-spec=...`
  - `disassembler_options_riscv` / `print_riscv_disassembler_options`: dynamic option metadata/help generation
- Operand formatting:
  - `print_insn_args(...)`: large template interpreter for base ISA, compressed (`C`), vector (`V`), standard extension (`W`), and vendor-specific (`X`) operands.
  - `maybe_print_address(...)`: reconstructs symbolic addresses from `AUIPC/LUI/C.LUI` + later offsets or `gp/tp`-relative forms.
  - `print_reg_list`, `riscv_get_spimm`, `riscv_zcmp_get_sregno`: helpers for Zcmp/Zcb compressed-stack encodings.
- Instruction decode:
  - `riscv_disassemble_insn(...)`: hash-assisted opcode lookup, XLEN resolution, extension filtering, alias suppression, `.insn` fallback for unknown words.
  - `print_insn_riscv(...)`: top-level entry; initializes private state, parses options once, uses mapping symbols to choose code vs data path, handles partial instruction fetches.
- Data-mode support:
  - `riscv_search_mapping_symbol`, `riscv_update_map_state`, `riscv_data_length`, `riscv_disassemble_data`
- Lifecycle:
  - `riscv_init_disasm_info(...)` allocates and seeds private state from ELF attributes and symbols.
  - `disassemble_free_riscv(...)` releases subset-list state.

Dependencies:
- `opcode/riscv.h` and included `opcode/riscv-opc.h` provide opcode tables, operand extractors, CSR declarations, extension metadata, register-name tables, vector-name tables, and match helpers.
- ELF/BFD headers (`elf-bfd.h`, `elf/riscv.h`, `elfxx-riscv.h`) provide ELF attribute access, section/symbol inspection, and mapping-symbol helpers.
- `disassemble.h` provides styled printing APIs and memory access callbacks.
- `libiberty.h` is used for allocation/string helpers like `xstrdup`, `xmalloc`, `concat`, `XNEWVEC`.

Integration role:
- This file is not just a formatter; it is the RISC-V policy layer for disassembly.
- It connects opcode-table matching with ELF-derived architecture metadata, disassembler CLI options, and symbol-table mapping semantics.
- It supports both ordinary instruction decoding and safe fallback dumping of arbitrary bytes as `.byte/.short/.word/.dword/.Nbyte` when bytes are data, unknown, or only partially readable.

Risks:
- Heavy use of static lazy initialization (`riscv_hash`, CSR hash, option metadata) assumes benign single-process initialization patterns; thread-safety is not evident in the visible code.
- `print_insn_args` is large and template-driven; modifier/table drift can cause internal-error output rather than compile-time failures.
- The address-comment reconstruction depends on tracking prior `LUI/AUIPC` state in `hi_addr[]`; instruction reordering or non-canonical materialization sequences will not be recognized.
- Mapping-symbol heuristics can affect whether bytes are decoded as instructions or data; wrong or missing symbols change output shape materially.
- Option parsing mutates the copied option string in place and only supports the explicitly recognized set.

Study notes:
- The visible decoder supports multiple operand dialects in one interpreter: base ISA, compressed, vector, Zc*, and vendor extensions.
- Unknown instructions are intentionally emitted as `.insn <len>, 0x...`, preserving byte-accurate round-trippable information better than raw hex text.
- The CSR printer lazily materializes a 4096-entry name table from `opcode/riscv-opc.h`, filtered by privilege-spec version and optionally prefixed with `th.` for certain T-Head vector CSR contexts.
- `print_insn_riscv` first fetches 2 bytes to determine instruction length, then refetches the full instruction; if only partial bytes are readable, it downgrades to data dumping rather than failing immediately.
