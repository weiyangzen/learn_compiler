## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-fp.s`
- Purpose: exhaustive MC encoding regression for PPC64 floating-point instructions, checked for both big-endian and little-endian output via `llvm-mc --show-encoding`.
- Important symbols/config: `CHECK-BE`/`CHECK-LE` prefixes, `powerpc64-unknown-unknown` vs `powerpc64le-unknown-unknown`, and heavy use of dotted forms (`fmr.`/`fadd.`/etc.) to verify Rc-bit variants.
- Coverage spans load/store, moves, arithmetic, fused multiply-add families, conversion/rounding, compare/select, and FPSCR access (`mffs`, `mtfsf`, `mcrfs`, etc.), including newer forms like `mffsce`, `mffscdrn`, `fcpsgn`, `ftdiv`, `ftsqrt`.
- Dependencies/integration: this is a pure assembler-front-end test; it depends on PowerPC MC opcode tables, register parsing, endian byte emission, and alias printing staying stable.
- Risks: coverage is broad but still incomplete; explicit `FIXME` lines document missing support/tests for `fcmpo`, `mtfsb0.`, and `mtfsb1.`. Because the file is hand-enumerated, opcode-byte drift or mnemonic alias changes can be noisy to maintain.
- Study notes: repeated BE/LE byte reversal makes endian behavior easy to inspect; dotted/non-dotted pairs usually differ only in the low bit of the final opcode byte, and single- vs double-precision forms often differ by the primary opcode nibble (`0xfc` vs `0xec`).

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-full-names.s`
- Purpose: checks printed assembly spelling when `-ppc-asm-full-reg-names` is enabled, not just raw encoding.
- Important symbols/config: Linux GNU triples, `-ppc-asm-full-reg-names`, and `CHECK-BE-SAME` / `CHECK-LE-SAME` for the 8-byte prefixed `paddi` encoding.
- It verifies that numeric-register input like `addi 1, 2, 700` is rendered back as `addi r1, r2, 700`, and that aliasing still prints canonically (`addi 1, 0, 700` becomes `li r1, 700`).
- Dependencies/integration: exercises the MC printer plus instruction alias selection, especially for prefixed instructions whose encoding spans two words.
- Risks: small file, so it is targeted rather than comprehensive; it mainly guards formatting regressions around register naming and a few alias/printer paths.
- Study notes: useful for distinguishing parser acceptance from printer policy; input may be shorthand, but expected output is the canonical full-register-name form.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-p8vector.s`
- Purpose: focused encoding test for a small Power8 vector subset.
- Important symbols/config: tests `vpksdss`, `vpksdus`, `vpkudus`, `vpkudum`, `vupkhsw`, and `vupklsw` under BE/LE triples.
- Coverage centers on pack/unpack opcodes for signed/unsigned doubleword-to-word style vector operations.
- Dependencies/integration: validates that the PowerPC MC layer exposes these ISA encodings and byte ordering correctly for both endiannesses.
- Risks: narrow scope; it only guards a handful of opcodes, so related vector instructions must be covered elsewhere.
- Study notes: the instruction families come in closely related opcode pairs, making this file a compact pattern reference for Power8 vector packing encodings.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-spe.s`
- Purpose: very large encoding regression for the Signal Processing Engine extension on PPC64.
- Important symbols/config: uses `%rN` and `%crN` register syntax, covers indexed and displacement memory forms, immediate forms, compare instructions producing CR fields, integer/vector-style SPE ops, and SPE floating-point instructions (`efd*`, `efs*`).
- Coverage includes load/store splat variants, merge/select/bitwise ops, saturating and multiply-accumulate families, shift/rotate/splat instructions, and a second large block of SPE scalar floating-point convert/compare/arithmetic operations.
- Dependencies/integration: exercises assembler parsing for SPE-specific mnemonics, alternate operand forms, CR operands, displacement scaling rules, and endian-correct emission.
- Risks: this file is highly manual and extremely dense; it is good at catching regressions but hard to audit for accidental gaps or duplicated expectations. It also assumes the backend continues to accept `%r`-prefixed syntax for this extension.
- Study notes: the file is useful as an opcode catalog. The first half emphasizes SPE integer/DSP semantics; the later `efd*` / `efs*` block shows the extension’s separate FP encoding space.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-vmx.s`
- Purpose: broad VMX/Altivec encoding regression, extended with later ISA additions including Power9 vector and decimal instructions.
- Important symbols/config: organized by facility: storage access, permute/formatting, integer arithmetic, compares, logical ops, shifts/rotates, floating-point vector ops, VSCR moves, and Power9 extras like `vcmpne*`, extract/insert, count-trailing-zero, parity, decimal BCD vector instructions.
- Dependencies/integration: depends on the PowerPC MC parser/printer/opcode tables for classic VMX plus newer ISA revisions, and on endian-correct byte serialization under both PPC64 and PPC64LE.
- Integration role: this is a cornerstone regression file for the vector instruction surface, combining legacy Altivec, crypto assists (`vcipher*`, `vsbox`, `vpmsum*`), SHA assists, and Power9 vector integer/decimal features in one place.
- Risks: several visible maintenance scars: `vpopcntd` is disabled with `BCHECK-*` comments rather than active checks, and there is mixed-era coverage in one monolithic file, which can make failures harder to localize. Manual byte listings are also brittle.
- Study notes: this file shows common encoding conventions cleanly: dotted compare forms usually toggle a bit in the same opcode family, LE output is byte-reversed, and newer Power9 instructions tend to cluster in later dedicated subsections.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding.s`
- Purpose: main general-purpose PPC64 MC encoding regression, spanning branch, CR, syscall, fixed-point load/store, arithmetic, compare, trap, logical, rotate/shift, system-register, and assorted newer facilities.
- Important symbols/config: uses symbolic fixups in branch tests (`fixup_ppc_br24`, `fixup_ppc_brcond14`, absolute variants), tests alias spellings (`sub` via `subf`, `li`-style behavior elsewhere), and includes both classic and newer instructions such as `setb`, `darn`, `addpcis`, `copy`/`paste.`, `msgsync`, `slbieg`, `stop`.
- Dependencies/integration: this is the broadest assembler-front-end regression here; it exercises fixup generation, instruction aliases, operand validation via accepted encodings, endian emission, and many opcode tables across ISA generations.
- Integration role: acts as the baseline safety net for the PowerPC backend’s normal integer/control instruction surface, complementing the more specialized FP/VMX/SPE files.
- Risks: coverage breadth comes with maintenance cost. There are explicit `FIXME` gaps for move-assist and parity instructions; some alias expectations are subtle and can break if printer or parser canonicalization changes. The file is also long enough that local regressions may be buried.
- Study notes: useful patterns include branch relocation kinds, DS-form low-bit constraints on some 64-bit memory ops, Rc/overflow suffix effects (`.` / `o`), and alias normalization such as `subf` checked as printed `sub`.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-errors.s`
- Purpose: negative test suite for PPC64 assembler diagnostics.
- Important symbols/config: runs `not llvm-mc` for both endian triples and checks emitted errors with `FileCheck`; expected failures cover invalid operands, invalid register numbers/names, out-of-range immediates, bad TLS usage, illegal memory forms, and prefixed ISA 3.1 operand constraints.
- Dependencies/integration: depends on precise diagnostic text from the MC parser and operand validators, not just failure/no-failure behavior.
- Integration role: complements encoding tests by locking down rejection paths and user-facing error quality for malformed PowerPC assembly.
- Risks: diagnostic-string tests are intentionally brittle; any wording changes in the assembler will require updates. The file also mixes many unrelated failure classes, so one parser behavior change can trigger multiple diffs.
- Study notes: this file documents operand rules well: signed vs unsigned 16-bit limits, DS-form alignment restrictions for `ld`, register number range checks, and which instructions require or forbid memory operands.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixup-apply.s`
- Purpose: verifies that resolvable PowerPC fixups are applied directly into emitted object bytes when symbol values are known in the same assembly unit.
- Important symbols/config: `.set` symbols (`target`..`target7`, `v1`..`v4`), `.text` and `.data` sections, arithmetic modifier forms like `@l`, `@ha`, `@h`, `@high`, `@higher`, `@highest`, local labels `1:`/`2:`, and object inspection with `llvm-readobj -S --sd`.
- Dependencies/integration: exercises assembler expression evaluation plus relocation/fixup lowering for halfword extractors and section data emission, with BE/LE byte expectations for final object contents.
- Integration role: important ABI/tooling test because it checks not just emitted fixup records but the final applied bytes in object sections when relocation can be resolved early.
- Risks: relies on exact semantics of high/adjusted-high extraction and addend carry behavior (`+0x8000@ha` cases). These are easy places for silent regressions if fixup application logic changes.
- Study notes: the file is a compact reference for PowerPC immediate-part extractors; the paired `@l` / `@ha` and `@high` / `@higha` expectations show how carry-adjusted upper parts are meant to materialize.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixup-explicit.s`
- Purpose: checks that GOT-based references always produce explicit relocations, even when the referenced symbol is local.
- Important symbols/config: local label `target:`, modifiers `@got`, `@got@ha`, `@got@l`, `@got@h`, DS-form loads, and relocation checks using `llvm-readobj -r` for `R_PPC64_GOT16`, `R_PPC64_GOT16_DS`, `R_PPC64_GOT16_HA`, `R_PPC64_GOT16_LO`, `R_PPC64_GOT16_HI`, `R_PPC64_GOT16_LO_DS`.
- Dependencies/integration: tests both assembly-time fixup kind selection and object relocation emission, for BE and LE targets.
- Integration role: directly relevant to ABI-correct code generation and linker interoperability, since GOT references must stay relocatable instead of being folded away.
- Risks: relocation-offset regexes are architecture-layout-sensitive, and GOT modifier semantics are easy to regress when refactoring expression handling.
- Study notes: good example of the difference between “encodable immediate syntax” and “must remain a relocation”; even a local `target` label is forced through explicit GOT relocation paths here.
