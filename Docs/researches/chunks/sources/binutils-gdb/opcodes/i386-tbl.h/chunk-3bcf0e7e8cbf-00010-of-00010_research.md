## `sources/binutils-gdb/opcodes/i386-tbl.h`

This chunk is a dense data table for x86 opcode/register description rather than executable logic. The visible tail of the opcode-entry array adds EVEX/VEX-era instruction forms such as `vcvttpd2dqsy`, `vcvttpd2udqs[x|y]`, `vcvttps2qqs`, `vminmax{bf16,ps,pd,ph,ss,sd,sh}`, `vcomx*`/`vucomx*`, `prefetchrst2`, `movrs`, and `vmovrs{b,w,d,q}`. Each entry is keyed by mnemonic enum (`MN_*`), opcode byte, opcode space (`SPACE_0F`, `SPACE_0F3A`, `SPACE_0F38`, `SPACE_MAP4`, `SPACE_MAP5`), plus several packed capability/operand/encoding bitfields. The repeated near-duplicate entries show that one logical mnemonic often expands into multiple encoding variants.

Important symbols visible here:
- `typedef unsigned short i386_op_off_t;`
- `static const i386_op_off_t i386_op_sets[]`  
  A large offset table, likely indexing opcode-set boundaries into another opcode array. Current values stay well below `65535`, so `unsigned short` is sufficient in this snapshot.
- `static const char i386_mnemonics[]`  
  A NUL-separated string pool of instruction names and pseudo-tokens. It includes ordinary mnemonics, feature-specific extensions, and assembler directives/tokens like `"{disp32}"`, `"{rex2}"`, `"{evex}"`, and `".insn"`.
- `static const reg_entry i386_regtab[]`  
  Register metadata table covering GPRs (`al`..`r31`), vector regs (`xmm/ymm/zmm0-31`), mask regs `k0-k7`, AMX `tmm0-tmm7`, MPX `bnd0-bnd3`, segment/control/debug/test regs, x87 stack aliases, instruction pointers, and status/control registers like `mxcsr`.
- `static const unsigned int i386_regtab_size = ARRAY_SIZE (i386_regtab);`

Dependencies visible by name but defined elsewhere:
- Table element types and macros: `reg_entry`, `ARRAY_SIZE`
- encoding/feature flags: `RegRex`, `RegRex64`, `RegRex2`, `RegVRex`, `RegFlat`, `RegIP`, `RegIZ`
- DWARF sentinel/mappings: `Dw2Inval`
- mnemonic enums and opcode-space enums: `MN_*`, `SPACE_*`

Integration role:
- `i386_mnemonics[]` provides the canonical mnemonic text pool.
- `i386_regtab[]` is the assembler/disassembler register dictionary, including encoding selectors and DWARF register-number mappings.
- `i386_op_sets[]` looks like an indexing structure that lets higher-level decode/encode code jump into subsets of the full opcode table efficiently.
- Together, these tables are ABI/tooling-relevant because they determine accepted assembly syntax, emitted/decoded encodings, and debugger/unwinder register identities.

Risks and maintenance concerns:
- The file is highly positional and table-driven; a single wrong bit or offset can silently misencode an instruction or misclassify operands.
- `i386_mnemonics[]` is compact but brittle: consumers must use stable offsets, so inserting/reordering strings can break parallel tables if generation is inconsistent.
- Register support for extended namespaces (`r16-r31`, `xmm/ymm/zmm16-31`, `RegRex2`, `RegVRex`) means feature-gating mistakes could expose invalid syntax on unsupported encodings.
- DWARF mappings in `regtab` are easy to regress because many entries use `Dw2Inval` or architecture-specific numbers.

Study notes:
- Treat the opcode rows as schema instances, not hand-readable code; compare families with the same mnemonic to understand how width, space, and operand forms vary.
- `i386_mnemonics[]` is best read as an interned string table: useful for locating new ISA surface area added in this chunk.
- `i386_regtab[]` reveals naming policy and encoding coverage, especially for extended GPR/vector registers and special aliases like `rip`, `eiz`, `st(0)`/`st0`, `fs.base`, and `mxcsr`.
- This chunk is only a partial file view, so relationships between `i386_op_sets[]` and the earlier opcode arrays are not visible here.
