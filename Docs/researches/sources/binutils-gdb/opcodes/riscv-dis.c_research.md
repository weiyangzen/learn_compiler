# Research: sources/binutils-gdb/opcodes/riscv-dis.c

Source group: `group-000574-3ff2beeaf536`
Grouped report: `Docs/researches/groups/group-000574-3ff2beeaf536_research.md`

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
