## `sources/binutils-gdb/gas/testsuite/gas/m68k/disperr.s`
- Purpose: tiny m68k GAS test case exercising function-style output with 68k frame setup plus 68881/68882 extended-precision moves.
- Important symbols: `_foo` is the only global entry; `_bar` is an unresolved external call target; `L1` is a local return label; the `gcc2_compiled.` and `___gnu_compiled_c:` markers mimic old GCC-emitted assembly.
- Key instructions/configuration: `link %a6,#-12` allocates a 12-byte frame; `fmovex %a6@(-12),%fp0` and `fmovex %fp0,%sp@-` exercise extended FP loads/stores with frame-relative and predecrement stack syntax; stack cleanup is split into `addqw #8,%sp` and `addqw #4,%sp`, which is notable because quick-add immediates are range-limited.
- Dependencies: relies on GAS m68k parser supporting Motorola/AT&T hybrid memory syntax like `%a6@(-12)` and `%sp@-`, plus FPU opcode support.
- Integration role: regression coverage for assembler handling of compiler-generated prologue/epilogue patterns mixed with FP stack traffic.
- Risks/study notes: the file is parser-focused, not behavior-validating; the split stack adjust suggests the exact encoding limits are part of what this testcase protects.

## `sources/binutils-gdb/gas/testsuite/gas/m68k/fido.s`
- Purpose: parser coverage for Fido-specific instructions and control-register operand forms.
- Important symbols: single global label `foo`.
- Key instructions/configuration: enumerates `trapx #0` through `trapx #15`; tests `sleep`; exercises `movec` both with raw control-register numbers (`#0xffe`, `#0xfff`) and named control registers (`%cac`, `%mbb`, `%mbo`), in both directions and with both data and address registers.
- Dependencies: depends on the Fido target description in GAS recognizing these opcodes and the Fido-specific control-register namespace.
- Integration role: ensures the backend accepts all legal immediate trap numbers and both numeric and symbolic `movec` operands.
- Risks/study notes: this is a positive matrix only; it is useful for operand grammar and register-class validation, especially because `movec` accepts both `%dN` and `%aN` here.

## `sources/binutils-gdb/gas/testsuite/gas/m68k/fmoveml.s`
- Purpose: verifies GAS handling of `fmoveml` and `fmovemx`, covering FP control-register moves, FP register-list moves, and mask/immediate forms.
- Important symbols: `foo` is the entry label; `sym = 0x22` provides a symbolic immediate for one `fmovemx` case.
- Key instructions/configuration: `fmoveml` covers `%fpcr/%fpsr/%fpiar` individually and in combined lists, to memory, from memory, and through `%d0`/`%a0`; `fmovemx` covers register lists (`%fp1/%fp3`, `%fp0-%fp7`), memory transfers, immediate masks like `&1`, `&0xff`, `&0x11`, register-mask transfers via `%d0`, and a symbolic mask `&sym`.
- Dependencies: requires the m68k FPU backend, register-list parser, and the syntax difference between control-register lists and FP data-register lists.
- Integration role: regression coverage for encoding/decoding direction, register-list normalization, and mask-based `fmovemx` forms.
- Risks/study notes: order-sensitive lists such as `%fpsr/%fpcr` and `%fpiar/%fpsr/%fpcr` matter; this file is useful for studying how GAS maps textual register lists onto bitmasks.

## `sources/binutils-gdb/gas/testsuite/gas/m68k/link.s`
- Purpose: boundary test for the `link` instruction’s displacement operand encoding.
- Important symbols: single global label `foo`.
- Key instructions/configuration: tests `link %a6,&imm` at `0`, `-4`, `-0x7fff`, `-0x8000`, `-0x8001`, `0x7fff`, `0x8000`, and `0x8001`, followed by `nop`.
- Dependencies: depends on GAS selecting the correct `link` form for the active m68k ISA and correctly parsing `&` immediates.
- Integration role: protects short-vs-extended displacement selection around signed 16-bit boundaries.
- Risks/study notes: the interesting cases are exactly `-0x8000/0x7fff` versus `-0x8001/0x8000`; off-by-one or sign-extension bugs would surface here.

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-coproc.s`
- Purpose: ColdFire coprocessor syntax/encoding coverage for two coprocessor units, `cp0` and `cp1`.
- Important symbols: `start` is the entry; `zero` and `one` are branch targets used by `cp0bcbusy` and `cp1bcbusy`.
- Key instructions/configuration: mirrors `cp0*` and `cp1*` forms for loads/stores in generic, byte, word, and long variants (`cp?ld`, `cp?ldb`, `cp?ldw`, `cp?ldl`, `cp?st*`); uses diverse addressing modes including register direct, `(%a0)`, `(%a0)+`, `-(%a0)`, and `16(%a0)`; also includes `cp?nop #8`.
- Dependencies: relies on the ColdFire coprocessor backend understanding coprocessor numbers, register/immediate field positions, and special mnemonics like `bcbusy`.
- Integration role: broad positive coverage for operand-order parsing and encoding symmetry between cp0 and cp1.
- Risks/study notes: the repeated cp0/cp1 blocks are meant to catch backend aliasing or numbering bugs; immediate fields like `#1,#0x123` vs `#3,#0` are likely testing width/placement constraints.

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-emac.s`
- Purpose: exhaustive ColdFire EMAC assembler testcase covering accumulator moves and a very large generated matrix of `mac.w` and `mac.l` operand combinations.
- Important symbols/configuration: no function labels; special EMAC registers include `%acc0`-`%acc3` and `%accext01`/`%accext23`; a comment marks the bulk section as “Automated mac insns for testing”.
- Key instructions/configuration: initial hand-written cases cover `mac.w`, `mac.l`, `movclr.l`, and `move.l` transfers between accumulators and general registers/address registers; the generated matrix spans signed-half operands like `%d1l`, `%a1u`, scale/round modifiers `<<`, `>>`, `#1`, `#-1`, and memory/update forms such as `(%a3)`, `(%a3)&`, `(%a2)+`, `(%a2)+&`, `10(%a6)`, `10(%a6)&`, `-(%a1)`, `-(%a1)&`.
- Dependencies: depends on ColdFire EMAC-specific register classes, operand suffixes (`l`/`u` halves), and the special postmodifier `&` syntax being recognized by GAS.
- Integration role: this is effectively a parser/encoder stress test for EMAC addressing, accumulator selection, and operand-order legality, with especially heavy focus on `%acc1`/`%acc2` forms in the generated matrix.
- Risks/study notes: the file is huge but almost entirely positive coverage, so it is strong for combinatorial acceptance and weaker for illegal-form diagnostics; the `&` suffixed memory forms and accumulator move variants are the most ABI/tooling-relevant areas to study.

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-fpu.s`
- Purpose: large ColdFire FPU opcode matrix covering unary ops, binary ops, move ops, conversions, comparisons, and FP register-list moves.
- Important symbols/configuration: no labels beyond `.text`; mnemonic families include plain, single-precision-style, and double-precision-style prefixed variants such as `fsqrt*`, `fssqrt*`, `fdsqrt*`, then similarly for `fabs`, `fneg`, `fdiv`, `fadd`, `fmul`, `fsub`, `fmove`, `fint`, `fintrz`, and `fcmp`.
- Key instructions/configuration: source operands span `%fp0`, `%d5`, `%a4@`, `%a3@+`, `%a2@-`, `%fp@(8)`, and `%pc@(.+0x1238)`; size suffixes include `b`, `w`, `l`, `s`, and `d`; the tail covers `fmovemd`/`fmovem` with both register lists (`%fp0-%fp3/%fp6`) and raw masks (`#0x27`, `#0xe1`).
- Dependencies: requires the ColdFire FPU backend, FPU register-list parser, PC-relative displacement parsing, and correct distinction between register-register and memory-to-FP forms.
- Integration role: broad assembler regression coverage for ColdFire FPU mnemonic tables and operand grammar, especially suffix-driven opcode selection.
- Risks/study notes: this is mainly a positive acceptance matrix; the most subtle areas are suffix overloads, PC-relative memory syntax, and the dual `fmovem` representations (explicit FP register lists versus numeric masks).
