# Research: sources/binutils-gdb/opcodes/frv-opc.h

Source group: `group-000546-676c6e3fdfef`
Grouped report: `Docs/researches/groups/group-000546-676c6e3fdfef_research.md`

## `sources/binutils-gdb/opcodes/frv-opc.h`

Purpose: generated public header for the FR-V opcode layer. It exposes disassembly hash configuration, VLIW state/entry points, the instruction enum space, and the parsed field container used by CGEN encode/decode paths.

Important symbols/configuration:
- Overrides disassembly hashing with `CGEN_DIS_HASH_SIZE 128` and `CGEN_DIS_HASH(buffer, value) (((value) >> 18) & 127)`, so FR-V dispatch keys off bits 18..24.
- `CGEN_VERBOSE_ASSEMBLER_ERRORS` enables richer assembler diagnostics.
- `FRV_VLIW_SIZE` is `8`, matching the widest FR550 packet; `PAD_VLIW_COMBO` pads shorter table rows with `UNIT_NIL`.
- `FRV_VLIW` stores active packet state: next slot, violation flag, machine/ELF flags, unit mapping, current legal combo row, and per-slot majors/instruction pointers.
- Public APIs: `frv_vliw_reset`, `frv_vliw_add_insn`, ISA classifiers, `spr_valid`.
- `enum cgen_insn_type` gives stable numeric IDs for every FR-V instruction and alias target, ending at `FRV_INSN_FNOP`; `MAX_INSNS` derives from that endpoint.
- `struct cgen_fields` is the operand/field scratch structure used before insertion and after extraction; it mirrors the architecture’s operand taxonomy.

Dependencies:
- Relies on CGEN core types such as `CGEN_ATTR_VALUE_ENUM_TYPE`, `CGEN_INSN`, and `CGEN_FIELDS`.
- Coupled directly to the generated `.c` file through enum values, field names, and VLIW/unit conventions.

Integration role:
- This header is the ABI surface for FR-V opcode consumers inside opcodes/binutils. Anything assembling, disassembling, or validating FR-V packets must include it.

Risks:
- Very large generated enum/field namespace; downstream code may accidentally depend on numeric ordering.
- `MAX_INSNS` is tied to the last enum constant, so insertion/reordering in regeneration affects table sizing.
- The header exposes structural details (`FRV_VLIW`, `cgen_fields`) rather than opaque APIs, which tightens coupling.

Study notes:
- Use this file as the map for the `.c`: it tells you what runtime state exists and which functions are meant to be called externally.
- The disassembly hash override is easy to miss but important for decode performance and table layout assumptions.
