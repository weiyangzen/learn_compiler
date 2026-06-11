## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a table-driven ISA description for KVX, spanning the tail of the `kv3_v1` opcode list and the start of the `kv3_v2` machine description. It is data, not algorithmic control flow: assembler/disassembler behavior is encoded through large static tables of instruction forms, registers, modifiers, relocations, and operand layouts.

**Purpose**
- The `kv3_v1` portion enumerates concrete instruction encodings for mnemonics such as `xlo`, `xso`, `xmma484*`, `lnor*`, `lor*`, `ord`, `ornd`, `xor*`, with single/double/triple-word forms for larger immediates.
- The `kv3_v2` portion defines the architectural namespace needed by the parser/encoder:
  - register file ranges: `kvx_kv3_v2_regfiles`
  - printable register names and aliases: `kvx_kv3_v2_registers`
  - decode lookup from logical register number to table index: `kvx_kv3_v2_dec_registers`
  - textual modifier suffixes: `mod_kv3_v2_*` and `kvx_kv3_v2_modifiers`
  - pseudo-relocation functions: `kvx_kv3_v2_pseudo_func`
  - relocation composition descriptors: `kv3_v2_*_reloc`
  - operand bitfield/reloc/register-class descriptors: `kv3_v2_*_opnd`

**Important symbols and configuration**
- Instruction descriptors use a consistent schema:
  - `.as_op`: mnemonic text
  - `.codewords[]`: opcode/mask pairs plus per-word flags like `kvxOPCODE_FLAG_IMMX0`, `kvxOPCODE_FLAG_IMMX1`, `kvxOPCODE_FLAG_LSU`, `kvxOPCODE_FLAG_ALU`
  - `.wordcount` and `.coding_size`: instruction length in 32-bit words / bits
  - `.bundling`: execution-slot and reservation metadata such as `Bundling_kv3_v1_LSU_X` or `Reservation_kv3_v1_ALU_TINY_Y`
  - `.format`: ordered operand descriptors, e.g. `&kv3_v1_upper27_lower10_opnd`
  - `.fmtstring`: assembly pretty-printer template
- The `xlo`/`xso` families show the immediate-extension pattern clearly:
  - 32-bit form uses compact immediates like `signed10`
  - 64-bit form splits into `upper27_lower10`
  - 96-bit form adds extension words via `extend27_upper27_lower10` or `extend27_offset27`
- `kvx_kv3_v2_registers` exposes extensive aliasing:
  - scalar GPR aliases like `$sp`, `$tp`, `$fp`, `$rp`
  - packed/vector aliases such as `$r0r1.lo`, `$r0r1r2r3.x`
  - large special/system register banks (`$s*`, `$vsfr*`)
  - matrix/tile/buffer/coproc register namespaces (`$a*`, grouped `a0..a63`, lane aliases `.x/.y/.z/.t`, `.lo/.hi`)
- `kvx_kv3_v2_pseudo_func` maps assembler pseudo-functions like `pcrel`, `got`, `gotoff`, `tls*`, `gotaddr` onto concrete relocation recipes, often with multiple width/mode variants (`PSEUDO_32_ONLY`, `PSEUDO_64_ONLY`, `PSEUDO_ALL`).
- Operand descriptors encode ABI-relevant bit placement:
  - bit widths and signedness/wrapping via `.width`, `.flags`
  - exact instruction bit slices in `.bfield`
  - allowable relocations in `.relocs`
  - legal register subsets through bitmap arrays such as `kv3_v2_registera_0_opnd_regs`

**Dependencies and integration role**
- This file depends on externally defined enums/macros/types like `kvxOPCODE_FLAG_*`, `Bundling_*`, `Reservation_*`, `BFD_RELOC_KVX_*`, `R_KVX_*`, `struct kvx_operand`, `struct kvx_reloc`, `struct pseudo_func`, and many predeclared operand/reloctable symbols.
- It is tightly integrated with GNU binutils/BFD:
  - BFD relocation constants are embedded directly in pseudo-reloc and reloc descriptors.
  - Assembler encoding, disassembler printing, and probably GAS expression lowering all consume the same tables.
- The visible operand definitions suggest code generation or templated emission rather than hand-written source: the naming is systematic, repetitive, and machine-like.

**Risks**
- Correctness is extremely table-sensitive: a wrong mask, shift, bundling class, or register bitmap silently changes encoding/decoding semantics.
- The dense alias tables mean off-by-one errors can misname registers without obvious compile-time failure.
- Pseudo-reloc variants with the same `.name` but different mode/bit-size rely on selection logic elsewhere; mismatches there would produce wrong relocation choice.
- The `fmtstring`/`.format` pairing must stay aligned; any operand order drift will break printed assembly or parser expectations.
- Because immediate encodings are split across words (`LO10/UP27/EX6/EX27`), ABI/toolchain interoperability depends on these descriptors exactly matching linker relocation semantics.

**Study notes**
- Read this as a declarative schema, not executable logic.
- Track one mnemonic family at a time; `xlo` and `xso` are good examples for understanding how 32/64/96-bit KVX encodings scale.
- For `kv3_v2`, the key conceptual layers are:
  1. register namespaces and aliases
  2. modifier suffix vocabularies
  3. relocation recipes
  4. operand bitfield layouts
- The repeated `_0/_1/_2/_3` register operand variants appear to enforce lane/alignment/subclass constraints through bitmap filters plus `bias`/`shift`, which is important for vector/matrix/tile operand legality.
