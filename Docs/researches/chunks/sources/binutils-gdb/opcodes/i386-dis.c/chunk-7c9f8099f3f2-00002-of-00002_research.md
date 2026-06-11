## `sources/binutils-gdb/opcodes/i386-dis.c`

This chunk is the operand-decoding and mnemonic-fixup core of the i386/x86-64 disassembler. It turns parsed prefix/VEX/EVEX/ModRM state in `instr_info` into final mnemonic text, operand text, styled annotations, and resolved branch/immediate targets. The visible code covers x87 decoding (`dofloat`), mnemonic-template expansion (`putop`), memory/register/immediate/jump operand printers (`OP_*` family), EVEX/VEX-specific operand handling, and many instruction-specific fixups (`CMP_Fixup`, `MOVSXD_Fixup`, `JMPABS_Fixup`, etc.).

Important symbols and configuration:
- `putop(...)` is the central mnemonic templating engine. It interprets template metacharacters (`A`, `B`, `C`, `E`, `F`, `Q`, `S`, `V`, `Z`, etc.) against `sizeflag`, syntax mode, prefixes, REX/REX2, and VEX/EVEX fields to build the printed mnemonic and optional `{evex}`, `{nf}`, `{dfv=...}`, rounding/broadcast suffixes.
- `OP_E_memory`, `OP_E`, `OP_G`, `OP_EX`, `OP_M`, `OP_R`, `OP_XMM`, `OP_VEX` are the main operand renderers. They decide between register vs memory forms, print Intel/AT&T size qualifiers, decode ModRM/SIB/displacements, apply EVEX broadcast/scaling semantics, and enforce some encoding constraints by appending `(bad)`.
- `intel_operand_size`, `print_register`, `print_vector_reg`, `append_seg`, `print_displacement`, `print_operand_value`, `oappend_immediate` are output helpers. They encode operand width, register naming class, segment override printing, styled literals, and symbol annotations.
- Immediate/address fetchers `get8s/get16/get16s/get32/get32s/get64` are low-level byte readers layered on `fetch_code(...)`; `set_op(...)` records computed operand addresses and RIP-relative status for downstream consumers.
- Fixup helpers rewrite decoded instructions after generic table dispatch: examples include `NOP_Fixup`, `REP_Fixup`, `NOTRACK_Fixup`, `CMPXCHG8B_Fixup`, `FXSAVE_Fixup`, `PREFETCHI_Fixup`, `PUSH2_POP2_Fixup`, and compare-immediate mnemonic specializers `CMP_Fixup`, `VPCMP_Fixup`, `VPCOM_Fixup`, `PCLMUL_Fixup`.
- Static tables like `Suffix3DNow`, `simd_cmp_op`, `vex_cmp_op`, `xop_cmp_op`, `pclmul_op` map extension immediates/suffix bytes to mnemonic fragments.

Dependencies visible in the chunk:
- Heavy dependence on `instr_info` fields: prefix bookkeeping, syntax selection, decoded `modrm`/`sib`, output buffers (`obuf`, `op_out`, `cm_out`), prefix tracking arrays, operand-address slots, and VEX/EVEX state.
- External tables and helpers are assumed from elsewhere in the file/repo: register-name arrays (`att_names*`), opcode tables (`dis386`, `float_reg`, `float_mem`, `float_mem_mode`, `fgrps`), style constants, prefix constants, and `fetch_code`.
- BFD integration is explicit in `oappend_immediate`: symbol annotation uses `section->owner`, executable/shared-object flags, and `symbol_at_address_func`.

Integration role:
- This is the formatting/semantic-validation layer after opcode-table selection and before final disassembler output. Generic opcode metadata appears to call these `OP_*`/fixup functions per operand or instruction, with this code mutating `instr_info` to mark consumed prefixes, illegal masking, EVEX usage, operand addresses, and bad encodings.
- The styled output helpers indicate this file feeds not just plain text disassembly but also consumers that understand style markers and comment annotations.

Risks and edge cases visible here:
- Correctness is highly stateful: many helpers both print text and mutate decoder state (`used_prefixes`, `rex2_used`, `vex.*`, `illegal_masking`, `has_skipped_modrm`). Ordering bugs are plausible.
- Many code paths use `abort()` on internal invariant failure; malformed tables or unexpected `bytemode`/template combinations can hard-crash instead of degrading gracefully.
- Buffer management is manual. Some paths guard with `snprintf`/size checks, but many `stpcpy`, direct pointer writes, and `sprintf` calls rely on upstream buffer sizing.
- EVEX/VEX handling is subtle: broadcast, masking, `ND/NF`, `REX2`, gather/scatter distinct-register rules, and operand swapping are encoded in scattered conditionals, which makes regressions likely when adding new instruction forms.
- Bad-encoding handling is inconsistent by design: some cases append `(bad)` while continuing to print operands, others reset state via `BadOp(...)`. That matters if downstream tooling compares exact disassembly strings.
- `DistinctDest_Fixup` uses `REX_X` for register-form `modrm.rm` high-bit extension; if intentional it matches local APX/EVEX rules, but it is non-obvious and worth verifying when studying APX support.

Study notes:
- Read `putop()` first: its template language explains most mnemonic suffix behavior and special prefix rendering.
- Then follow operand families in order: `print_register`/`intel_operand_size` -> `OP_E_memory` -> `OP_E`/`OP_EX`/`OP_VEX`.
- The fixup functions are best understood as post-decode patches attached from opcode tables; compare them against opcode-table entries elsewhere in `i386-dis.c`.
- For ABI/binary-tooling relevance, pay attention to how relative targets (`OP_J`), absolute offsets (`OP_OFF64`), symbol annotations, segment overrides, and RIP-relative addressing are recorded in `set_op(...)` and printed.
