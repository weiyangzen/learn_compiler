## `sources/binutils-gdb/opcodes/ppc-opc.c`

This chunk is the tail of the PowerPC SPE2 opcode definition table: a dense, table-driven mapping from mnemonic strings to binary encodings, masks, CPU feature gating, and operand layouts. It ends with `spe2_num_opcodes = ARRAY_SIZE (spe2_opcodes);`, so this table is meant to be iterated by generic assembler/disassembler logic rather than hard-coded per instruction.

Important visible symbols and configuration:
- Encoding builders: `VX(...)`, `VX_RB_CONST(...)`, `VX_SPE_CRFD(...)`, `VX_SPE2_HH(...)`, `VX_SPE2_SPLATB(...)`, `VX_SPE2_DDHH(...)`, `VX_SPE2_CLR(...)`, `VX_SPE2_OCTET(...)`, `VX_OFF_SPE2_MASK`, `VX_SPE2_EVMAR(...)`.
- Match masks: `VX_MASK`, `VX_RB_CONST_MASK`, `VX_SPE_CRFD_MASK`, `VX_SPE2_HH_MASK`, `VX_SPE2_SPLATB_MASK`, `VX_SPE2_DDHH_MASK`, `VX_SPE2_CLR_MASK`, `VX_SPE2_OCTET_MASK`.
- ISA/feature gate: every entry is tagged `PPCSPE2`, so these mnemonics are only valid when SPE2 support is enabled.
- Operand descriptors: register fields like `RD`, `RA`, `RB`, `RS`, condition-register field `CRFD`, and many specialized immediate forms such as `UIMM`, `SIMM`, `EVUIMM`, `EVUIMM_LT8`, `EVUIMM_LT16`, `EVUIMM_1/_2/_4/_8`, `..._EX0`, plus subword selectors like `DDD`, `BBB`, `HH`, `DD`, `MMMM`, `NNN`.

Visible instruction families:
- Dot-product / accumulate families: many `evdotp*`.
- Unary/vector transforms: `evabs*`, `evneg*`, `evext*`, `evrnd*`, `evcnt*`, `evpopcntb`.
- Unpack/saturate/min-max: `evunpk*`, `evsat*`, `evmax*`, `evmin*`.
- Shift/rotate/splat/permutation/select: `evsl*`, `evsr*`, `evrl*`, `evsplat*`, `evperm*`, `evswap*`, `evselbit*`.
- Loads/stores with splat and endian/offset variants: `evldb*`, `evldd*`, `evstd*`, `evstw*`, `evsth*`, etc.
- Multiply/add/sub/div and fused variants: `evmh*`, `evmb*`, `evmw*`, `evadd*`, `evsubf*`, `evdiv*`.
- Compare/set and reduction-style ops: `evcmp*`, `evset*`, `evsum*`, `evsad*`, `evabsdif*`.
- Pack/interleave/merge: `evpk*`, `evilv*`, `evdlv*`.
- Final count symbol: `spe2_num_opcodes`.

Dependencies and integration role:
- This code depends on macro definitions and operand enum definitions that are not shown here; those macros clearly encode bitfields and operand extraction/printing rules.
- The table is ABI/tooling-relevant because it defines what mnemonics the assembler accepts, what encodings it emits, and how the disassembler prints SPE2 instructions.
- The specialized operand forms imply tight coupling to parser/formatter code elsewhere that knows immediate range rules and odd SPE2 field layouts.

Risks and study notes:
- The table is very large and manually curated, so alias/duplication mistakes are a real maintenance risk.
- Visible same-encoding duplicates deserve scrutiny, for example opcode slot `VX (4, 461)` appears as both `evdotpwssmi` and `evdotpwsssi`, and `VX (4, 493)` appears as both `evdotpwssmia` and `evdotpwsssia`. These may be intentional aliases, but this chunk alone cannot prove that.
- Mnemonics with trailing `.` such as `evseteqb.` likely model record-setting variants via distinct opcode entries rather than a generic suffix rule.
- Many families differ only by suffixes encoding signedness, accumulation, saturation, lane width, or addressing mode; when studying this file, it is useful to group by macro shape and operand schema, not by mnemonic alphabetically.
