## `sources/binutils-gdb/opcodes/kvx-opc.c`

Partial-view note: this chunk is a large static metadata block for the KVX `kv3_v1` ISA inside GNU `opcodes`; the visible code is table-driven, not algorithmic.

**Purpose**
- Defines assembler/disassembler-facing ISA data for KVX `kv3_v1`: register namespaces, aliases, decode lookup tables, operand encodings, relocation recipes, textual modifiers, and scheduler/resource reservation tables.
- Acts as the glue layer between symbolic KVX syntax and binary encoding details consumed by binutils components.

**Important symbols and configuration**
- `kvx_kv3_v1_regfiles[]`: register-file boundaries and decode offsets for GPR/PGR/QGR/SFR and vector/block/tile/matrix/coproc-style groups. This is the top-level register namespace layout.
- `kvx_kv3_v1_registers[]`: canonical register dictionary plus many aliases and packed/sub-lane names.
  - Examples visible here: scalar aliases like `$sp`, `$tp`, `$fp`, `$rp`; system regs like `$pc`, `$ps`; vector/system families like `$vsfr*`; grouped array regs like `$a0..a63`, `$a0_lo`, `$a0.x`, `$a0a1`, `$a0a1a2a3`.
- `kvx_kv3_v1_dec_registers[]`: reverse/decode map from logical register numbers to entries in `kvx_kv3_v1_registers[]`; essential for disassembly choosing a printable name.
- Modifier string tables such as `mod_kv3_v1_scalarcond`, `mod_kv3_v1_comparison`, `mod_kv3_v1_rounding`, `mod_kv3_v1_variant`, aggregated by `kvx_kv3_v1_modifiers[]`.
- `kvx_kv3_v1_pseudo_func[]`: pseudo-relocation functions exposed to assembly syntax, including `signed32`, `gotoff`, `got`, `gotaddr`, `pcrel`, and TLS forms (`tlsgd`, `tlsle`, `tlsld`, `dtpoff`, `tlsie`), often with separate 32/43/64-bit encodings and mode gates like `PSEUDO_32_ONLY` / `PSEUDO_64_ONLY`.
- `struct kvx_reloc ...`: relocation descriptors mapping logical immediates to ELF relocation sequences like `R_KVX_S43_PCREL_EX6 + UP27 + LO10`. These capture absolute, PC-relative, GOT-relative, TP-relative, and TLS cases.
- `struct kvx_operand ...`: operand schemas defining type, width, signedness/wrapping, accepted relocations, allowed register masks, and bitfield placement.
  - Immediate examples: `kv3_v1_signed16_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend6_upper27_lower10_opnd`.
  - Register-class examples: `kv3_v1_registera_opnd`, `kv3_v1_registerm_opnd`, `kv3_v1_systems3_opnd`.
  - Modifier examples: `kv3_v1_rounding_opnd`, `kv3_v1_scalarcond_opnd`, `kv3_v1_variant_opnd`.
- Resource/scheduling data:
  - `kvx_kv3_v1_resource_names[]`, `kvx_kv3_v1_resources[]`.
  - Reservation tables like `Reservation_kv3_v1_ALU_FULL_table`, `..._LSU_AUXR_AUXW_table`, `..._BCU_table`; these encode per-cycle unit usage for issue/resource modeling.

**Dependencies**
- `elf/kvx.h`: visible source of relocation enum names like `R_KVX_*`.
- `opcode/kvx.h`: likely defines `struct kvx_Register`, `struct kvx_operand`, operand type enums, register class enums, relocation helper structs, and `kvxSIGNED`/`kvxWRAPPED`.
- `bfd.h` and `libbfd.h`: BFD relocation identifiers such as `BFD_RELOC_KVX_*` used by pseudo-relocation descriptors.
- Standard headers are incidental here; the real dependency surface is ELF/BFD/opcode KVX ABI definitions.

**Integration role**
- Assembler side: pseudo functions and operand descriptors tell GAS/opcodes how to parse immediates, register classes, modifiers, and relocation-bearing expressions.
- Disassembler side: register/decode tables and modifier strings provide human-readable names and suffixes.
- Linker/ELF ABI side: `kvx_reloc` and pseudo relocation entries bridge textual operands to concrete `R_KVX_*` relocation records.
- Scheduler/model side: reservation tables provide machine resource accounting for instruction issue classes.

**Risks**
- High synchronization risk: these tables must stay consistent with `elf/kvx.h`, `opcode/kvx.h`, and any assembler/parser logic. A single off-by-one in register indexes or bitfield positions would silently corrupt encoding/decoding.
- Alias density is very high. Multiple printable names for one underlying register make canonicalization and round-trip disassembly fragile.
- Relocation definitions are split across BFD reloc IDs and ELF reloc enums; mismatches can break linking or emit wrong fixups.
- Many register-class operands are encoded as dense bitmask arrays. These are hard to audit manually and easy to regress if generated data changes.
- Reservation tables are data-heavy and repetitive; scheduler/resource regressions are likely to be subtle and architecture-specific.

**Study notes**
- Read this as generated ISA metadata, not hand-written business logic.
- The core mental model is:
  1. register file ranges define namespaces,
  2. register tables define names/aliases,
  3. operand tables define encoding layout and admissible values,
  4. reloc tables define how symbolic immediates become ELF fixups,
  5. reservation tables define execution-resource costs.
- The operand naming convention is informative:
  - `upper27_lower10`, `extend6_upper27_lower10` describe split immediate layouts.
  - suffixes like `_0/_1/_2/_3`, `E/O`, `M4` indicate constrained register subclasses or alignment/lane restrictions.
- Because this is only a partial chunk, no conclusions should be drawn yet about instruction opcode rows or any code that consumes these tables.
