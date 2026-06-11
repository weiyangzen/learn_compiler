## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a dense, data-only slice of the KV3 v1 opcode descriptor table. It enumerates instruction forms for arithmetic/logic (`max*`, `min*`, `nand*`, `neor*`, `nior*`), multiply/accumulate and media-style ops (`mul*`, `mma*`, `msbf*`, `sbfx*`, `sbmm*`), shifts/rotates (`sll*`, `sra*`, `srl*`, `rol*`, `ror*`), control/system ops (`nop`, `ret`, `rfe`, `sleep`, `stop`, `tlb*`, `waitit`, `syncgroup`, `scall`), PC-relative formation (`pcrel`), and LSU store/load-family encodings (`sb`, `sh`, `sw`, `sd`, `so`, `sq`, `xlo`). The role is clearly declarative: each record describes one concrete assembly spelling plus one encoding form.

Important symbols and structure visible here:
- `.as_op` is the mnemonic string.
- `.codewords[]` holds one to three instruction words, each with `.opcode`, `.mask`, and `.flags`.
- `.wordcount` and `.coding_size` distinguish 32/64/96-bit encodings.
- `.flags` combine ISA-mode gating (`kvxOPCODE_FLAG_MODE64|kvxOPCODE_FLAG_MODE32`) with extension/functional-unit tags such as `IMMX0`, `IMMX1`, `ALU`, `MAU`, and `LSU`.
- `.bundling` pairs a bundling class with a reservation class, e.g. `Bundling_kv3_v1_TINY`, `..._MAU_X`, `..._LSU_Y`; this ties opcode definitions to packetization/scheduling constraints, not just bit encodings.
- `.format[]` points to operand descriptor objects like `kv3_v1_registerw_opnd`, `kv3_v1_signed10_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend27_upper27_lower10_opnd`, `kv3_v1_splat32_opnd`, and system-register operand classes.
- `.fmtstring` defines operand rendering, showing this table likely serves both assembly parsing and disassembly printing.

Dependencies visible from the chunk are all table-driven metadata providers: operand descriptor symbols, bundling/reservation enums, and opcode-flag constants. Immediate-extension handling depends on paired/triple word forms with `IMMX0`/`IMMX1`, especially for long immediates (`w064`, `s037`, `s054`, extended offsets). Several mnemonics appear multiple times with the same base opcode family but different operand decoders, such as `rswap`, `set`, `wfxl`, and `wfxm`; that implies downstream code must resolve variants by operand typing, not mnemonic alone.

Integration and study notes:
- The chunk shows the core pattern of this file: one semantic instruction often expands into several encoding variants (`simple`, `double`, `triple`, splat/immediate/register forms).
- LSU entries encode addressing mode directly in operand descriptors and format strings: plain offset, conditional store, scaled addressing, and extended-offset multiword forms.
- System/control instructions are encoded as zero-operand or single-operand table entries with tight masks, likely matching privileged ISA behavior elsewhere.

Risks in this slice are mostly maintenance and correctness risks from repetition:
- High duplication makes mask/opcode drift easy across sibling variants.
- Multiword immediate forms rely on exact pairing of main opcode bits, `IMMX*` flags, and operand extractors; any mismatch would silently misencode/disassemble.
- Reused opcode patterns with different operand classes can create ambiguity if parser/disassembler ordering is wrong.
- Bundling/reservation metadata is security/perf relevant for assemblers and simulators; a wrong class would not change syntax but could break packet legality or scheduling analysis.

Study this file as a generated ISA schema rather than hand-written logic: compare sibling entries within one mnemonic family first, then trace how operand descriptor names map to bitfield layouts and how bundling classes partition ALU/MAU/LSU/system instructions.
