## `sources/binutils-gdb/opcodes/mep-opc.c`
Machine-generated CGEN implementation for MeP opcode metadata. It is the concrete assembler/disassembler data source: ISA/config filters, instruction format descriptors, opcode/syntax tables, macro-instruction aliases, hash helpers, and CPU-descriptor initialization all live here.

- Important symbols:
  - `mep_all_core_isas_mask` / `mep_all_cop_isas_mask` plus `init_*` functions lazily build bitsets for core vs coprocessor ISA membership.
  - `mep_config_map[]` and `mep_config_index` define runtime-selected CPU/config state: ELF CPU flags, endianness, VLIW width, per-cop ISA masks, core ISA mask, and optional-instruction mask.
  - `check_configured_mach`, `mep_cgen_insn_supported`, and `mep_cgen_insn_supported_asm` are the main admission gates. They combine instruction attributes (`MACH`, `ISA`, `CONFIG`, optional feature bits) with the current CPU/config. The asm-only path also suppresses `MEP_INSN_BSR12` under `MEP_IVC2_SUPPORTED` + `ISA_EXT_COP1_64`.
  - The many `ifmt_*` constants are instruction encoding layouts: bit width, mask, and operand field list. They are the bridge between abstract operands and real bit positions.
  - `mep_cgen_insn_opcode_table[MAX_INSNS]` is the full generated instruction database. Each entry couples mnemonic syntax, one `ifmt_*`, and fixed opcode bits.
  - `mep_cgen_macro_insn_table` / `mep_cgen_macro_insn_opcode_table` define alias instructions such as `nop` and zero-displacement load/store/coprocessor forms.
  - `mep_cgen_init_opcode_table` plugs all of this into `CGEN_CPU_DESC`, builds regex matchers, and installs asm/disasm hash callbacks.
- Dependencies visible here:
  - Local/generated interfaces: `mep-desc.h`, `mep-opc.h`.
  - ELF target flags: `elf/mep.h`.
  - CGEN/libiberty helpers: bitset ops, `CGEN_*` attribute macros, `xmalloc`, `memset`.
- Integration role:
  - This file is effectively the ABI between generated MeP instruction descriptions and the generic CGEN assembler/disassembler engine.
  - Enum order from the header must stay aligned with `mep_cgen_insn_opcode_table`; `MAX_INSNS` is consumed directly during initialization.
  - Macro instructions are not just pretty names: they are added as extra `CGEN_INSN` entries with regexes, so assembler matching sees them as first-class aliases.
- Risks:
  - Global mutable state (`mep_config_index`, lazily initialized bitsets) is not obviously thread-safe.
  - Manual edits are unsafe; regeneration would overwrite them.
  - Correctness depends on strict coupling among generated enums, attribute tables, operand fields, and opcode arrays.
  - `mep_cgen_init_opcode_table` heap-allocates macro `CGEN_INSN` storage and leaves lifetime management to the descriptor owner.
  - The instruction space is very large and contains reserved/hidden/no-dis entries, so debugging lookup mismatches can be tedious.
- Study notes:
  - Read this top-down as: config filters -> encoding formats (`ifmt_*`) -> base opcode table -> macro aliases -> hashing/init.
  - The coprocessor/VLIW instruction families are encoded in the same master table as core instructions; the support predicates are what separate them at runtime.
  - Repeated mnemonics like `mov`, `cp*`, and alias forms rely on operand syntax plus format masks rather than unique names.

## `sources/binutils-gdb/opcodes/mep-opc.h`
Machine-generated public header for the same MeP opcode dataset. It defines configuration macros, instruction IDs, operand-field storage, and the external interface consumed by assembler/disassembler code.

- Important symbols/configuration:
  - `CGEN_DIS_HASH_SIZE` is forced to `1` and `CGEN_DIS_HASH(...)` always returns `0`, meaning disassembly uses a single bucket rather than a richer opcode hash.
  - `mep_config_map_struct` is the runtime configuration record: name, config enum, ELF CPU flag, endianness, VLIW width, per-width coprocessor ISA bitsets, aggregate cop/core ISA bitsets, and optional-instruction mask.
  - `MEP_CONFIG`, `MEP_CPU`, `MEP_OMASK`, `MEP_VLIW*`, `MEP_COP*_ISA`, `MEP_CORE_ISA` are convenience macros over `mep_config_map[mep_config_index]`.
  - `MEP_IVC2_SUPPORTED` is a compile-time feature define used by the `.c` file’s asm filtering path.
  - `MEP_INSN_CORE_P` and `MEP_INSN_COP_P` are lazy-evaluated predicates built on the exported ISA bitset globals and `mep_insn_supported_by_isa`.
  - `CGEN_INSN_TYPE` is the master enum for every real, reserved, alias, and coprocessor instruction variant; `MAX_INSNS` is derived from its last value.
  - `struct cgen_fields` is the operand extraction/insertion scratch structure. Its members mirror named bitfields used in the format tables, including core fields, immediates, control/cop registers, and IVC2/VLIW-specific operands.
- Dependencies visible here:
  - Requires CGEN types such as `CGEN_INSN`, `CGEN_CPU_DESC`, and `CGEN_ATTR_VALUE_BITSET_TYPE` from prior included headers.
  - Exposes C linkage guards for C++ consumers.
- Integration role:
  - This is the shared contract between generated parser/printer code and the opcode table implementation.
  - Enum values are positional IDs into the opcode table in `mep-opc.c`; any drift would break instruction lookup.
  - `struct cgen_fields` is the common currency for parse, insert, extract, and print stages, even though the init macros here are empty.
- Risks:
  - The enum is enormous and tightly coupled to generated tables; off-by-one or regeneration mismatch bugs would be catastrophic.
  - Runtime behavior depends on a single global config index rather than per-context config objects.
  - The hardcoded disassembly hash override may trade simplicity for lookup cost.
  - Feature gating is split between compile-time defines (`MEP_IVC2_SUPPORTED`) and runtime option masks/config enums, which can make support rules non-obvious.
- Study notes:
  - Treat this header as the schema for the `.c` tables: enum names identify entries, `cgen_fields` names identify operand slots, and `mep_config_map_struct` identifies runtime selection knobs.
  - The visible naming convention is consistent: `f_*` fields in `struct cgen_fields` correspond directly to `F(...)` references in instruction formats.
