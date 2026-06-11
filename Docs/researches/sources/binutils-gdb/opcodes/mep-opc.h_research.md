# Research: sources/binutils-gdb/opcodes/mep-opc.h

Source group: `group-000564-35eb6fbf4f51`
Grouped report: `Docs/researches/groups/group-000564-35eb6fbf4f51_research.md`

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
