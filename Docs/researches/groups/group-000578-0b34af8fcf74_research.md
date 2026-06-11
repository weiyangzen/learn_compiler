## `sources/binutils-gdb/opcodes/sparc-opc.c`
- Purpose: core SPARC opcode/feature database for GNU opcodes. It defines architecture masks, hardware capability sets, the large `sparc_opcodes[]` instruction table, architecture lookup, ASI/membar/prefetch/coprocessor register name maps, and small encode/decode helpers.
- Important symbols/configuration: `MASK_*`, aggregate arch macros like `v6`, `v9d`, `m8`; hardware sets `HWS_*`/`HWS2_*`; `sparc_opcode_archs[]`; `sparc_opcode_lookup_arch`; condition-field macros (`COND`, `CBCOND`, `MCOND`, `RCOND`); generator macros such as `COMMUTEOP`, `ldtxa`, `wrasr`, `rdasr`, `rdpr`, `wrpr`, `rdhpr`, `wrhpr`; `sparc_opcodes[]`; `asi_table`; `sparc_encode_asi`/`sparc_decode_asi`; generic `lookup_name`/`lookup_value`; `sparc_encode_membar`, `sparc_encode_prefetch`, `sparc_encode_sparclet_cpreg`.
- Dependencies: `sysdep.h` for libc/config portability, `opcode/sparc.h` for all instruction-encoding macros (`F1/F2/F3/...`), flag bits (`F_ALIAS`, `F_DELAYED`, `F_FLOAT`, etc.), hardware-capability constants, struct definitions, and enum values. Uses `strcmp` via `string.h` from `sysdep.h`.
- Integration role: this is the table-driven contract both assembler and disassembler rely on. Comments explicitly state mnemonic instances must stay consecutive for the assembler, while disassembly depends on masks/flags and alias preference ordering. The visible table spans scalar loads/stores, branches/traps, register-window ops, synthetic aliases, FP ops, VIS/crypto/SPARC5/M8 extensions, and privileged/hyperprivileged register access.
- Risks: order sensitivity is a hard runtime constraint; macro-generated families make local edits easy to get subtly wrong; aliases and overlapping masks can shadow each other; ASI decode returns the first matching synonym for duplicate numeric values, so textual round-trips are not canonical; linear scans are simple but maintenance-heavy across thousands of entries.
- Study notes: learn the operand mini-language in the `args` strings (`[1+2],d`, `z,I,d`, etc.), the flag semantics, and how capability gating is split between architecture mask plus `hwcap/hwcap2`. The bottom-of-file helper tables show how non-instruction named operands are normalized.

## `sources/binutils-gdb/opcodes/spu-dis.c`
- Purpose: SPU disassembler entrypoint implementing `print_insn_spu` for objdump/GDB-style consumers.
- Important symbols/configuration: static `spu_disassemble_table[1<<11]`; lazy initializer `init_spu_disassemble`; opcode classifier `get_index_for_opcode`; main printer `print_insn_spu`. Argument decoding is driven by `op_index->arg[]` and `DECODE_INSN_*` macros from `opcode/spu.h`.
- Dependencies: `disassemble.h` for `disassemble_info`, `opcode/spu.h` for `struct spu_opcode`, operand tags (`A_T`, `A_S18`, etc.), insn-type enums (`RRR`, `RI18`, `LBT`, ...), decode macros, and mnemonic tags (`M_BI`, `M_SYNC`, ...). Reads the opcode table from externs `spu_opcodes[]` and `spu_num_opcodes`.
- Integration role: builds a fast top-level decode table keyed by the high 11 bits, then refines matching based on instruction format width. Unknown instructions fall back to `.long 0x...`; known instructions are rendered with mnemonic, optional branch/sync suffix bits, operands, and a hex comment for larger immediates.
- Risks: lazy static initialization is not synchronized; `init_spu_disassemble` assumes opcode 0 is always populated and uses slot 0 as the init sentinel; decode precedence depends on the exact mask order in `get_index_for_opcode`; formatting behavior mixes numeric and symbolic address output based on callback availability.
- Study notes: the key idea is “decode by progressively narrower opcode masks according to insn type”. The branch-like suffix logic is separate from the opcode table and is keyed by enum position (`tag = op_index - spu_opcodes`), so table order matters indirectly.

## `sources/binutils-gdb/opcodes/spu-opc.c`
- Purpose: materializes the SPU opcode table from the shared instruction definition include file.
- Important symbols/configuration: `spu_opcodes[]`, `spu_num_opcodes`, and the local `APUOP`/`APUOPFB` macro adapters that map entries from `opcode/spu-insns.h` into `struct spu_opcode`.
- Dependencies: `opcode/spu.h` for `struct spu_opcode`; `opcode/spu-insns.h` for the actual instruction inventory and per-instruction metadata.
- Integration role: acts as the single compiled source of truth for SPU opcode metadata that `spu-dis.c` consumes via extern declarations.
- Risks: correctness is almost entirely delegated to the included table file and the expected macro signature; any schema drift between `spu-insns.h` and these adapters silently breaks the generated table shape.
- Study notes: this is a classic X-macro table builder. The interesting logic is not here, but in how the include file is structured and reused.

## `sources/binutils-gdb/opcodes/sysdep.h`
- Purpose: portability umbrella header for the opcodes library, intended to be included instead of `config.h`.
- Important symbols/configuration: compile-time guard `#ifdef PACKAGE` error; includes `config.h`, `<stdlib.h>`, `<string.h>`, and `ansidecl.h`; fallback declaration for `stpcpy`; `opcodes_error_handler` alias; `OPCODES_SIGJMP_BUF`, `OPCODES_SIGSETJMP`, `OPCODES_SIGLONGJMP` abstraction over `sigsetjmp` vs `setjmp`.
- Dependencies: generated `config.h` feature macros like `HAVE_DECL_STPCPY` and `HAVE_SIGSETJMP`; `_bfd_error_handler` must exist in the broader binutils/BFD environment.
- Integration role: centralizes host/compiler feature handling so opcode/disassembler sources can assume a consistent environment without including `config.h` directly.
- Risks: inclusion contract is strict; code that includes `config.h` separately may trip the guard or create inconsistent feature visibility. The jump-buffer abstraction intentionally changes signal-mask behavior depending on platform support.
- Study notes: this file is small but foundational. Many sources rely on it for `strcmp`, `abort`, and portability macros without mentioning those headers directly.

## `sources/binutils-gdb/opcodes/tic30-dis.c`
- Purpose: disassembler for TMS320C30 instructions, including normal, parallel, and branch forms.
- Important symbols/configuration: instruction-class macros (`GET_TYPE`, `TWO_OPERAND_*`, `PAR_STORE`, `BRANCHES`); state types `struct instruction`; lookup routine `get_tic30_instruction`; operand printers `get_register_operand`, `get_indirect_operand`; TMS-float converter `cnvt_tmsfloat_ieee`; renderers `print_two_operand`, `print_three_operand`, `print_par_insn`, `print_branch`; entrypoint `print_insn_tic30`; global `_pc`.
- Dependencies: `opcode/tic30.h` for instruction/register/addressing tables (`tic30_optab`, `tic30_paroptab`, `tic30_regtab`, `tic30_indaddr_tab`) and operand metadata; `disassemble.h`; libc/math.
- Integration role: decodes a 32-bit instruction directly from `info->buffer`, finds the template by masked comparisons, and formats architecture-specific addressing modes, parallel issue syntax, branch targets, and immediate floats.
- Risks: many fixed-size local buffers and manual string assembly; `_pc` is global mutable state; float conversion depends on host floating-point behavior; branch symbol annotation only uses the first symbol in `info->symbols`; template scans are linear.
- Study notes: the design is table-driven but with substantial per-architecture formatting logic. The indirect-address printer is the most architecture-specific part, especially the mode/displacement synthesis.

## `sources/binutils-gdb/opcodes/tic4x-dis.c`
- Purpose: disassembler for TI TMS320C3x/C4x, with CPU-version-aware decoding and pretty-printing.
- Important symbols/configuration: hash sizes `TIC4X_HASH_SIZE`, `TIC4X_SPESOP_SIZE`; global decode state `tic4x_version`, `tic4x_dp`, `optab`, `optab_special`, `registernames`; PC adjustment helper `tic4x_pc_offset`; print helpers for registers, immediates, conditions, indirect/direct/relative addresses; opcode hashing via `tic4x_hash_opcode` and `tic4x_hash_opcode_special`; main decoder `tic4x_disassemble`; public `print_insn_tic4x`.
- Dependencies: `opcode/tic4x.h` for instruction/register/condition/indirect tables and bit-extract macros; `libiberty.h` for `xcalloc`; `disassemble.h`; libc/math.
- Integration role: lazily builds a hashed opcode lookup table per selected machine, tracks `DP` state from certain instructions, and formats operands from a compact argument-string DSL in `tic4x_inst_t`.
- Risks: extensive mutable static state makes the decoder non-reentrant; `optab_special` has fixed capacity 8; direct-address printing depends on previously seen `DP`; float rendering again uses host arithmetic; CPU-version switches invalidate and rebuild caches.
- Study notes: the operand-format mini-language in `tic4x_print_op` is the core abstraction. Special-collision handling exists because the top-bit hash is not always unique enough for full-width matching.

## `sources/binutils-gdb/opcodes/tic54x-dis.c`
- Purpose: disassembler for TMS320C54x, including template matching, extended multiword instructions, and parallel instruction formatting.
- Important symbols/configuration: `print_insn_tic54x`; lookup helpers `has_lkaddr`, `get_insn_size`, `tic54x_get_insn`; renderers `print_instruction`, `print_parallel_instruction`; operand string helpers `sprint_dual_address`, `sprint_indirect_address`, `sprint_direct_address`, `sprint_mmr`, `sprint_condition`, `sprint_cc2`.
- Dependencies: `opcode/tic54x.h` for instruction templates/macros (`FL_PAR`, `FL_EXT`, `XMEM`, `MOD`, `ARF`, etc.); `coff/tic54x.h` for symbol/register-related definitions; `disassemble.h`; libc/math/errno/stdlib.
- Integration role: fetches the first 16-bit word, finds a matching template, optionally fetches extension words depending on opcode shape and lk-addressing rules, then prints either one instruction or a `name || parname` pair.
- Risks: multiword matching depends on `has_lkaddr` heuristics; direct-address output is explicitly approximate (“guess what DP is”); operand formatting is large and branchy, with many architecture-specific cases packed into one function; unknown instructions are normalized through a fallback template rather than a hard failure.
- Study notes: unlike the SPU/TIC4X hash-based decoders, this one stays template-scan-based and compensates with more nuanced size/address-mode logic. The `enum optype` dispatcher in `print_instruction` is the key to reading the file.
