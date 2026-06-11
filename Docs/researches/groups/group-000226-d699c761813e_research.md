## `sources/binutils-gdb/gas/testsuite/gas/h8300/t09_xor.s`
H8/300SX opcode matrix for `xor` across `.b/.w/.l`, immediate/register/memory operands, and nearly every addressing form rooted at `_start`; `.h8300sx` enables the extended register/address syntax and the trailing hex comments document expected encodings. It integrates as assembler regression coverage for operand-size selection and EA encoding; main risks are comment drift, the sheer duplication making maintenance errors easy, and limited study of illegal forms or relocation-specific cases.
## `sources/binutils-gdb/gas/testsuite/gas/h8300/t10_and.s`
Same structure as `t09_xor.s`, but for `and`, exercising the same H8/300SX register classes, displacement widths, auto-inc/dec modes, and absolute addresses with opcode comments beside each case. Its role is to prove mnemonic-specific encoding differences without changing operand coverage; study note is that it is best read as a differential companion to `t09_xor.s`, and the same duplication/comment-sync risks apply.
## `sources/binutils-gdb/gas/testsuite/gas/h8300/t11_logs.s`
Large H8/300SX coverage file for unary logical/shift/rotate instructions (`not`, `shll/shlr`, `shal/shar`, `rot*`, `rotx*`) across byte/word/long sizes, fixed counts, immediate counts, and register-supplied counts from `_start`. Important configuration is `.h8300sx` plus the inline expected bytes; integration role is broad regression coverage of special shift-count encodings and memory/register forms, while risks are missing negative/count-boundary tests and high susceptibility to copy-paste mistakes.
## `sources/binutils-gdb/gas/testsuite/gas/h8300/t12_bit.s`
Focused H8/300SX bit-operation test for `bset/bclr/bnot/btst`, boolean-bit load/store ops (`bor`, `band`, `bld`, `bst`, etc.), conditional variants (`/eq`, `/ne`, `z` forms), and field ops `bfld`/`bfst`. `_start` is the only symbol, and the inline opcode comments make this both parser and encoder coverage for bit-immediate, bit-register, and absolute-memory forms; the main risk is narrow address-mode coverage compared with the arithmetic files.
## `sources/binutils-gdb/gas/testsuite/gas/h8300/t13_otr.s`
“Others” bucket for H8/300SX control-flow and system instructions: short/long branches, bit-conditional branch forms, `jmp/jsr`, `rts/rte` variants, traps, `ldc/stc`, CCR/EXR logical ops, `sleep`, and `nop`, with layout influenced by `.org`, `lab_12`, and global `_start`. It integrates as non-ALU assembler coverage for displacement calculation and privileged/control register syntax; study notes are the visible branch offset formulas (`.+2`, `.+4`) and the risks of silent offset/comment mismatches.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/add.s`
PA-RISC 1.1 syntax enumerator for register `add` families (`add/addl/addo/addc/addco`) and their completers (`l`, `tsv`, `c`) across the condition-code suffix space. Dependencies are `.level 1.1`, general register syntax, and completer parsing; it integrates as positive-path parser/encoder coverage, with limited value for edge immediates or operand-boundary validation because no expected bytes or corner constants are present.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/add2.s`
PA 2.0 extension of add-family coverage, primarily the `*` completer syntax and combinations with `l`, `tsv`, and `dc`, plus the PR gas/11395 regression note checking unconditional 32/64-bit `add` assembly. `.LEVEL 2.0` is the key switch, and the file’s role is to catch PA2-specific completer parsing/encoding regressions; risk is that only two explicit regression lines target the cited bug.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/addi.s`
Immediate-add coverage for `addi/addio/addit/addito` and their `tsv`, `tc`, and combined completers using a single representative literal `123`. It depends on HPPA immediate-field parsing and completer ordering, and serves as positive syntax coverage rather than exhaustive field-range validation; study note is that completer permutation handling is the real target, not arithmetic semantics.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/branch.s`
Broad PA-RISC 1.1 branch/control-flow test with labels (`branch_tests`, `movb_tests`, `comb_tests`, `addb_tests`, etc.) covering `bl/b/gate/blr/bv/be/ble`, compare-and-branch families, immediate/register branch variants, nullification `,n`, and bit branches. Integration role is parser/relocation coverage for branch target syntax and completer combinations; risks are positive-only coverage and sparse explicit corner cases for displacement reach or annul/nullify interactions.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/branch2.s`
PA 2.0 branch supplement centered on `bb` using `%sar`/control registers and the branch-stack instructions `clrbts/popbts/pushnom/pushbts`. `.LEVEL 2.0` and `%cr11`/`%sar` syntax are the important dependencies; this integrates as coverage for PA2-specific control-flow forms, with small scope but good value for specialized parser paths.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/comclr.s`
Comparator/clear instruction coverage for `comclr` and immediate `comiclr` over the full PA-RISC compare completer set. It is a compact positive-path syntax test depending on register/immediate compare-field parsing; risk is absence of nullified or PA2-specific variants and no visible encoding oracle.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/copr.s`
Minimal coprocessor-operation smoke test using `copr` with small and large operation numbers and optional `,n`. Its role is to ensure the assembler accepts coprocessor op syntax and nullification on this instruction class; study note is that the file is intentionally tiny and therefore weak on operand-range/error coverage.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/coprmem.s`
Coprocessor memory-access coverage for indexed and short-memory loads/stores (`cldwx/clddx/cstwx/cstdx/cldws/...`) with `s/m/sm/mb/ma` completers and explicit `%sr0` addressing. It integrates as EA/parser coverage for coprocessor memory forms; the inline comment about gas misparsing `%r5(0,%r4)` records a known syntax ambiguity risk and study target.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/dcor.s`
PA 1.1 decimal-correction coverage for `dcor`, `idcor`, and `dcor,i` across condition-style suffixes like `sbz/shz/sdc/...`. Important symbols are only the mnemonics and completers; integration role is to keep older decimal-correction syntax accepted and encoded, with the main risk being low breadth beyond completer permutations.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/dcor2.s`
PA 2.0 version of decimal-correction coverage using `*`-prefixed completers and `dcor,i,*...` forms. `.LEVEL 2.0` is the key dependency, and the file’s value is specifically in PA2 completer parsing; it is small but targeted.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/deposit.s`
Older deposit/extract-style coverage for `dep/zdep`, variable-width forms `vdep/zvdep`, and immediate-source variants `depi/zdepi/vdepi/zvdepi`. The important configuration is field-position/width syntax (`5,10`, `4,10`) and signed immediates like `-1`; integration role is parser/encoder coverage of bitfield insertion forms, with limited checking of boundary widths.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/deposit2.s`
Word-oriented deposit syntax (`depw/depwi`) with zeroing and `%sar`-driven variable-position forms, covering both register and immediate sources. It integrates as the newer PA-RISC spelling for deposit operations and helps distinguish fixed-position vs `%sar` encodings; risk is still mainly positive-only coverage.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/deposit3.s`
PA 2.0 doubleword deposit coverage (`depd/depdi`) plus `*` completers and `%sar` variants. `.LEVEL 2.0` and doubleword field syntax are the essential dependencies; study note is that it mirrors `deposit2.s` structurally, so cross-file diffs reveal how PA2 widens both data size and completer space.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/ds.s`
Very small syntax test for `ds` across the compare/condition completer family. Its integration role is simply to keep this specialized instruction wired into completer parsing and encoding tables; risk is extremely narrow functional coverage.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/extract.s`
Legacy extract coverage for `extru/extrs` and variable-width `vextru/vextrs`, again mainly enumerating completer permutations. It depends on bitfield position/width syntax and integrates as parser coverage for extraction forms; study note is that this is the extraction counterpart to `deposit.s`.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/extract2.s`
Word-form extract coverage (`extrw,u` and `extrw,s`) with both fixed positions and `%sar`-selected positions. It helps verify the assembler distinguishes signed vs unsigned extraction and immediate vs `%sar` forms; risks remain lack of boundary field tests and no explicit encoding comments.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/extract3.s`
PA 2.0 doubleword extraction file for `extrd,u` and `extrd,s` with `*` completers and `%sar` forms. It integrates as the PA2 doubleword analogue of `extract2.s`; the study value is mostly comparative, showing how syntax scales from word to doubleword.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fmem.s`
Floating-point memory-access coverage for indexed and short forms (`fldw*/fstd*/fstq*`) across `s/m/sm/mb/ma` completers and `%sr0` addressing. Dependencies are floating register syntax `%fr*` and HPPA load/store EA syntax; the file integrates as FPU memory parser coverage, but it does not target LR-half naming bugs.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fmemLRbug.s`
Procedure-shaped regression test for left/right floating subregister naming (`%fr6R/%fr6L/%fr6`) across short, indexed, and segmented memory forms, wrapped in `.proc/.callinfo/.entry` and returning via `bv %r0(%r2)`. Its role is focused bug coverage for assembler handling of LR aliases in both loads and stores; risk is that it is tightly bug-driven and not broad FPU memory coverage.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_comp.s`
Core floating-point compute coverage for copies, abs/sqrt/rnd, binary ops (`fadd/fsub/fmpy/fdiv/frem`), fused forms (`fmpyadd/fmpysub`), and `xmpyu` across `sgl/dbl/quad` formats. It depends on FPU register pairing rules and format completers, and integrates as broad positive syntax coverage for arithmetic op tables; study note is the deliberate mix of low and high FP register numbers.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_comp2.s`
PA 2.0 floating compute supplement covering `fmpyfadd/fmpynfadd` and sign-manipulation ops `fneg/fnegabs`, especially with LR half-register names. `.LEVEL 2.0` and `%frXR/%frYL` syntax are critical here; the file’s role is to catch PA2 and LR-register parser issues missed by the baseline FP compute tests.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_conv.s`
Exhaustive floating conversion syntax matrix for `fcnvff`, `fcnvxf`, `fcnvfx`, and `fcnvfxt` across all `sgl/dbl/quad` source-destination combinations. It integrates as coverage of conversion mnemonic families and format cross-products; risk is mainly maintainability because the file is mechanically repetitive and easy to desynchronize during opcode-table updates.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_fcmp.s`
Dense enumerator for floating compare predicates, testing `fcmp` in `sgl/dbl/quad` modes against the full predicate alias set (`false?`, `=T`, `!?<=`, `true`, etc.). This is valuable parser coverage because predicate spelling/alias handling is subtle and table-driven; study note is that it is more about mnemonic normalization than numeric behavior.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_misc.s`
Single-instruction smoke test for `ftest` under the floating-point namespace. It exists to ensure the mnemonic is accepted and emitted at all; the obvious risk is that one-line scope catches only gross parser regressions.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/imem.s`
Integer memory-access coverage with exported labels (`integer_memory_tests`, `integer_indexing_load`, etc.) for base, indexed, short, modified, and cache-control-like forms (`ldcwx/ldcws`) plus byte-endian store variants `stbys`. It depends on `.EXPORT`, `%sr0`, and the HPPA memory completer syntax, and integrates as core EA/parser coverage; study note is the explicit separation between ordinary, indexed, and short-memory sections.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/immed.s`
Tiny immediate/address-construction test for `ldo`, `ldil L%...`, and `addil L%...`. Its main dependency is field-selector syntax (`L%`) for large constants, making it an important relocation/parser smoke test despite minimal size.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/logical.s`
PA 1.1 logical-op matrix for `or/xor/and/andcm` with the standard compare-style completers. It integrates as parser/encoder coverage of logical instruction tables and shared completer handling; risks are positive-only scope and absence of immediate logical forms in this file.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/media.s`
PA 2.0 multimedia/halfword instruction coverage for `hadd/hsub`, averaging, halfword shifts, shift-adds, mixes, and `permh`. `.LEVEL 2.0` is required, and the file integrates as coverage of the media extension opcode space; study note is that immediate-limited forms (`1/2/3`, `13`, `0321`) are the key syntax knobs being exercised.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/perf.s`
Very small PA 2.0 performance-monitor test for `pmenb` and `pmdis` with and without `,n`. It mainly verifies mnemonic availability and nullification parsing for this niche instruction family; risk is near-zero breadth beyond that.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/purge.s`
PA-RISC purge/TLB/cache maintenance coverage for `pdtlb/pitlb/pdc/fdc/fic` and extended `*e` variants with optional `,m` and different space registers. Its role is specialized system-instruction parser coverage for memory-management opcodes; study note is the deliberate `%sr0` vs `%sr4` split.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/purge2.s`
PA 2.0 supplement adding `,l` completers to purge/TLB operations. This is narrowly targeted at the PA2 syntax extension and is best read as a delta from `purge.s`; the risk is that it covers only two mnemonic families.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sh1add.s`
Coverage for `sh1add/sh1addl/sh1addo` across the full add completer family. It integrates as parser/encoder coverage for shift-add-by-1 instruction aliases and their overflow/long variants; study note is that its structure matches `sh2add.s` and `sh3add.s`, enabling easy opcode-table comparison.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sh2add.s`
Same matrix as `sh1add.s`, but for shift-add-by-2 forms. Its value is mostly ensuring the assembler distinguishes the immediate shift amount embedded in the mnemonic family; duplication is high, so copy-paste drift is the main maintenance risk.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sh3add.s`
Same pattern again for shift-add-by-3 forms. Integration role is completing the family coverage for shift-add aliases; study note is that all three files together verify mnemonic-to-opcode selection more than operand parsing.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/shift.s`
Legacy shift/merge coverage for `vshd` and immediate-count `shd`, each exercised across the standard completer set. It integrates as parser/encoder coverage of the older shift-right-merge syntax; risks are absence of `%sar`-driven PA2 forms, which are split into later files.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/shift2.s`
PA 2.0 “format shift right” coverage for `shrpw` with both `%sar`/`%cr11` and literal counts. This file’s role is to validate newer count-source syntax and condition completers on word shift-right-pair operations; study note is the intentional mixing of `%sar` and control-register spellings.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/shift3.s`
PA 2.0 doubleword shift-right-pair coverage for `shrpd` with `*` completers and both register-sourced and immediate counts. It integrates as the doubleword extension of `shift2.s`; risk is that it remains syntax-focused with no boundary count cases.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/shladd.s`
Large PA 1.1 matrix for `shladd` with shift counts `1/2/3`, plus `l` and `tsv` variants across the full arithmetic completer family. This is important opcode-selection coverage because the count is an explicit operand rather than encoded in the mnemonic name; the main risks are repetition and missing invalid-count tests.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/shladd2.s`
PA 2.0 counterpart to `shladd.s`, adding `*` completers to the same count/variant matrix. `.LEVEL 2.0` drives availability, and the file integrates as PA2 syntax coverage for this instruction family; best study approach is diffing it against `shladd.s` to isolate PA2 grammar changes.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/special.s`
Tiny PA 1.1 system/special-instruction test for `gfw` and `gfr` with optional `,m`. Its job is simply to ensure these uncommon mnemonics survive parser and opcode-table changes; scope is intentionally minimal.
## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/spop.s`
Special-function operation coverage for `spop0`..`spop3` with varying operand counts, large op values, and optional `,n`, plus an inline note about a gas parsing bug around `5 %r5`. It integrates as parser coverage for awkward spop operand grammars; the comment is the key study note because it documents a real ambiguity the tests are skirting.
