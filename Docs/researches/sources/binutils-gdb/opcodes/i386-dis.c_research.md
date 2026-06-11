# Research: sources/binutils-gdb/opcodes/i386-dis.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/i386-dis.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/i386-dis.c/chunk-7c9f8099f3f2-00001-of-00002_research.md` |
| 2 | 262144-353018 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/i386-dis.c/chunk-7c9f8099f3f2-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7c9f8099f3f2-00001-of-00002`

## `sources/binutils-gdb/opcodes/i386-dis.c`

- **Purpose:** Table-driven i386/x86-64 disassembler backend for GNU `opcodes`/GDB. This chunk contains the core decode state, prefix/VEX/EVEX parsing, mnemonic/operand selection, syntax formatting, and a very large portion of the opcode tables for legacy, SSE, AVX, XOP, EVEX, APX/REX2, and x87.

- **Important symbols and configuration:**
  - `struct instr_info` is the central per-instruction decode state: address mode, prefix flags, REX/REX2/VEX/EVEX fields, ModRM/SIB, output buffers, operand metadata, syntax mode, and ISA flavor (`amd64` vs `intel64`).
  - `struct dis_private` caches fetched instruction bytes (`the_buffer`) and tracks read progress for bounded decode.
  - `fetch_code`, `fetch_modrm`, `fetch_error` implement safe staged byte loading through `disassemble_info` callbacks.
  - `ckprefix` scans legacy prefixes plus `REX`/`REX2`, records ordering, and rejects bogus combinations; `prefix_name` maps encoded/virtual prefixes to printed names.
  - `print_insn` is the main entry point used by `print_insn_i386[_att|_intel]`. It parses options from `info->disassembler_options`, decodes one instruction, formats operands, emits style-aware text, and fills branch metadata in `disassemble_info`.
  - `get_valid_dis386` is the recursive dispatcher that walks the decode tables (`reg_table`, `mod_table`, `rm_table`, `prefix_table`, `x86_64_table`, `three_byte_table`, `xop_table`, `vex_table`, `vex_len_table`, `vex_w_table`, plus EVEX-generated tables).
  - `i386_dis_printf`, `oappend`, `oappend_register` handle styled output, including embedded style markers in generated strings.
  - `onebyte_has_modrm` / `twobyte_has_modrm` are correctness-critical fast paths that decide whether ModRM must be fetched before table refinement.
  - Large static tables (`dis386`, `dis386_twobyte`, `prefix_table`, `three_byte_table`, etc.) encode instruction selection declaratively via `struct dis386 { name, op[], prefix_requirement }` and operand handler callbacks like `OP_E`, `OP_G`, `OP_VEX`, fixup handlers, and special sentinels such as `USE_PREFIX_TABLE`.

- **Dependencies visible here:**
  - External headers: `disassemble.h`, `opcode/i386.h`, `opintl.h`, `libiberty.h`, `safe-ctype.h`, `sysdep.h`.
  - Strong runtime dependency on `disassemble_info` callbacks: `read_memory_func`, `memory_error_func`, `fprintf_styled_func`, `print_address_func`.
  - Generated/auxiliary decode fragments included inline: `i386-dis-evex-reg.h`, `i386-dis-evex-prefix.h`, `i386-dis-evex-x86-64.h`, `i386-dis-evex.h`, `i386-dis-evex-len.h`, `i386-dis-evex-w.h`, `i386-dis-evex-mod.h`.
  - Uses BFD types like `bfd_vma` and machine flags from `info->mach`.

- **Integration role:**
  - This file is the decode/formatting engine behind x86 disassembly in GNU tooling.
  - It bridges raw instruction bytes to human-readable assembly in both AT&T and Intel syntaxes, while also reporting semantic metadata such as branch targets and instruction class.
  - The design is split between generic control flow (`print_insn`, `get_valid_dis386`, prefix parsing) and ISA-extension data tables, which lets new encodings be added mostly by table growth plus operand/fixup helpers.

- **Risks and maintenance hotspots:**
  - Decode correctness is tightly coupled to table consistency. If an opcode’s ModRM behavior changes but `onebyte_has_modrm`/`twobyte_has_modrm` are not updated, `MODRM_CHECK` comments indicate stale-field bugs or aborts can result.
  - Prefix handling is subtle: legacy prefixes, mandatory SIMD prefixes, VEX implicit prefixes, EVEX promotion rules, REX/REX2 legality, and “unused must be all-ones” checks all interact. Small changes can silently misdecode or over-report `(bad)`.
  - Recursive table dispatch in `get_valid_dis386` depends on many encoded invariants (`USE_*` sentinels, table widths, `vindex` selection). Misaligned enum/table edits are high-risk.
  - Output generation mixes semantic decode with syntax-specific mnemonic macros (`putop` contract) and operand postprocessing; regressions can appear as formatting-only bugs even when decode is right.
  - The file uses many magic indexes/enums and partial generated tables, so review/debugging requires cross-checking both this file and included fragments.

- **Study notes:**
  - Start with the execution path `print_insn -> ckprefix -> table selection -> get_valid_dis386 -> operand callbacks`.
  - Treat `struct dis386` as the schema for the whole decoder: table entries either name a concrete mnemonic or redirect into another table.
  - Separate three concerns while reading: byte fetch/state mutation, table-based opcode selection, and final syntax rendering.
  - EVEX/APX support is layered onto older VEX machinery; the `evex_type`, `vex.*` fields, and `PREFIX_REX2_ILLEGAL` checks show how newer encodings are retrofitted into the same pipeline.
  - The x87 area at the end of the chunk is a parallel mini-decoder using `float_mem`, `float_reg`, and `fgrps`, distinct from the main integer/SIMD tables.

### Chunk 2: `chunk-7c9f8099f3f2-00002-of-00002`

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
