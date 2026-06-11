## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s` (partial chunk)

This chunk is a dense positive test corpus for GAS’s AArch64 SVE assembler frontend. It enumerates valid spellings and operand combinations rather than implementing runtime logic: the visible content is almost entirely standalone instruction lines covering parsing, operand normalization, and likely encoding coverage for many SVE memory, arithmetic, predicate, and reduction forms.

Important visible coverage areas:
- Memory/load families: `ld1sw`, `ld1w`, structured loads `ld2*`/`ld3*`/`ld4*`, first-fault loads `ldff1*`, non-fault loads `ldnf1*`, non-temporal loads `ldnt1*`, and raw `ldr` into `p*`/`z*`.
- Arithmetic/bit ops: `lsl`, `lsr`, `lslr`, `lsrr`, `mad`, `mla`, `mls`, `msb`, `mul`, `neg`, `not`, `orr`.
- Predicate ops and traversal: `nand`, `nands`, `nor`, `nors`, `orn`, `orns`, `orr`, `orrs`, `pfalse`, `pfirst`, `pnext`.
- Reductions and prefetch: `orv`, `prfb`.

Key operand/configuration patterns visible:
- Repeated lower/upper-case spellings verify case-insensitive parsing.
- Both braced and unbraced vector operands appear for some loads, e.g. `z0.d` vs `{z0.d}`.
- Predication modes are exercised with `/z` and `/m`, mostly using `p0`, `p2`, `p7`, `p15`.
- Addressing modes are heavily stressed: scalar+scalar (`[x0,x0]`), scalar+vector (`[x0,z0.d,...]`), vector-base (`[z0.d,#0]`), immediate+`mul vl`, `lsl`, `uxtw`, `sxtw`, `sp`, and `xzr`.
- Boundary immediates are explicitly sampled, e.g. `#-8`, `#7`, `#255`, `#-256`, shift extremes, and wide ORR immediates like `#0x7fffffff7fffffff`.

Dependencies and integration role:
- This file depends on GAS AArch64+SVE instruction parsing and operand validation; the surrounding testsuite likely assembles this source and compares encodings/disassembly, but that harness is not visible here.
- The chunk acts as regression coverage for assembler acceptance of legal SVE syntax variants and edge-case operand forms, especially around addressing/shift encodings and predicate-controlled operations.

Risks and caveats from the visible slice:
- This is only a positive corpus in the excerpt; invalid-form rejection coverage is not visible.
- The chunk is mechanically repetitive and large, which improves coverage but raises maintenance risk when ISA syntax changes.
- The excerpt starts mid-line and ends mid-instruction family, so local structure, comments, and any organization present elsewhere in the file are not visible.
- Because expected encodings/output files are not shown, this chunk alone confirms intended accepted syntax breadth more than exact binary correctness.

Study notes:
- Read it as a matrix: mnemonic family × element width (`.b/.h/.s/.d`) × predicate mode × addressing mode × immediate edge values.
- The most ABI/tooling-relevant detail is operand-form normalization: GAS is being taught to accept canonical and alternate spellings for the same SVE instruction class.
- Structured loads and first-fault/non-fault/non-temporal loads appear to be major focus areas in this slice, suggesting these are historically error-prone parser/encoder paths.
