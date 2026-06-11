# Research: sources/binutils-gdb/opcodes/i386-opc.h

Source group: `group-000549-4e4ed94be635`
Grouped report: `Docs/researches/groups/group-000549-4e4ed94be635_research.md`

## `sources/binutils-gdb/opcodes/i386-opc.h`
Purpose: core type/schema header for Intel/AMD x86 opcode descriptions in GNU opcodes. It defines the feature bits, operand typing model, opcode modifier encoding, instruction template layout, and register table entry format used to describe the ISA.

- Important symbols/configuration:
  - `enum i386_cpu`: exhaustive feature/ISA gating list, from baseline `Cpu186` through SSE/AVX/AVX-512, AMX, APX, TDX, CET, SEV/SNP, pseudo-architectural flags like `Cpu64`, `CpuNo64`, and mode/attribute markers.
  - `CPU_FLAGS_COMMON`, `i386_cpu_attr`, `i386_cpu_flags`: packed bitfield/array unions for fast feature checks and compact storage. Comments explicitly require enum ordering and `CPU_FLAGS_COMMON` sync.
  - `enum` for opcode modifier bit positions plus `i386_opcode_modifier`: encodes instruction metadata such as ModRM presence, jump class, operand-size behavior, prefix legality, VEX/EVEX requirements, masking/broadcast/SAE/static rounding, dialect, ISA64 specificity, APX `nf`/`rex2`, and optimization hints.
  - `enum operand_class`, `enum operand_instance`, `i386_operand_type`: compact operand taxonomy covering register classes, immediates, displacements, base/index capability, and memory widths up to `Tmmword`.
  - `insn_template`: central instruction record with `mnem_off`, packed opcode metadata, CPU requirements, and `operand_types[MAX_OPERANDS]`.
  - `reg_entry`: register-name lookup entry with operand type, register-extension flags (`RegRex`, `RegRex64`, `RegVRex`, `RegRex2`), logical register number, and DWARF mappings.
- Dependencies: includes `opcode/i386.h` and `<limits.h>`. `opcode/i386.h` must provide shared x86 definitions such as `MAX_OPERANDS`. `CHAR_BIT` is normalized locally if missing.
- Integration role: this header is the contract between opcode table generators / table definitions and assembler-disassembler logic. `insn_template` ties together mnemonic offsets from `i386-mnem.h`, encoding-space selectors (`SPACE_*`), pseudo-prefix markers (`Prefix_*`), CPU gating, and operand constraints, so parsers/encoders can validate syntax and emit correct machine code.
- Risks:
  - Bitfield layout and enum order are highly stability-sensitive; multiple comments warn that “last” items and sync points must not move without coordinated code changes.
  - The unions expose both named bitfields and raw `array[]` views, so any mismatch in widths/order breaks feature tests.
  - Several encodings reuse fields for multiple meanings (`extension_opcode` vs. 3DNow opcode suffix; `operandconstraint`, `jump`, `prefixok`, `evex`, etc. each multiplex small integers), which is compact but easy to misuse.
  - Compiler-specific bitfield packing assumptions are partially mitigated by the array form, but native-layout dependence is still visible in comments.
- Study notes: this file is best read as a data-model spec rather than executable logic. The comments around `Opcode_*`, `SPACE_*`, `Prefix_*`, `VEX*`, `EVEX*`, and `CPU_FLAGS_COMMON` are the key to understanding how generated opcode tables encode semantics compactly enough for the assembler/disassembler to share one representation.
