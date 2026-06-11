## `sources/llvm-project/llvm/test/MC/ELF/section-omitted-attributes.s`
Purpose: regression test for ELF `.section`/`.pushsection` reuse when later directives omit flags/type/entsize. It depends on `llvm-mc` text emission and `FileCheck`, and documents inferred defaults for existing sections plus the `.rodata*`/`.lds_bss` special cases; risk is silent breakage in section state caching.

## `sources/llvm-project/llvm/test/MC/ELF/section-quoting.s`
Purpose: checks GNU-as-compatible quoting/escaping of section names containing quotes or spaces. Important inputs are `.section bar-"foo"` and quoted names; integration role is parser/printer normalization, with risk around string tokenization differences between parse and pretty-print paths.

## `sources/llvm-project/llvm/test/MC/ELF/section-sym-err.s`
Purpose: verifies that naming a section after an already-defined symbol is rejected cleanly, including equated symbols. It exercises error reporting paths in `llvm-mc` and guards against crashes or wrong diagnostics in symbol/section namespace collisions.

## `sources/llvm-project/llvm/test/MC/ELF/section-sym.s`
Purpose: tests how section symbols are created when multiple `foo` sections exist, especially COMDAT/group variants. Dependencies are `llvm-mc`, `llvm-readobj`, and relocation/symbol table inspection; the key integration point is that `.long foo` must relocate to the first section symbol, with risk around section-symbol indexing and group handling.

## `sources/llvm-project/llvm/test/MC/ELF/section-sym2.s`
Purpose: validates forward references to section symbols and COMDAT/non-COMDAT `.debug_info` sections. Important symbols are `.rodata`, `data`, `.debug_info`, `.debug_abbrev`, `x0/x1/x2`; integration role is relocation plus symbol-table emission for section references before definition, with risk around undefined-vs-section symbol classification.

## `sources/llvm-project/llvm/test/MC/ELF/section-type-changed.s`
Purpose: rejects incompatible later section type changes while allowing the GNU `.eh_frame` unwind/progbits compatibility case. It exercises `.section` and `.pushsection` type reconciliation logic; main risk is either over-accepting illegal type changes or regressing the special `.eh_frame` exception.

## `sources/llvm-project/llvm/test/MC/ELF/section-unique-err1.s`
Purpose: negative test for `unique` section syntax requiring an absolute numeric ID. Dependency is `llvm-mc` parser diagnostics; risk is accepting non-constant expressions and corrupting ELF unique-section bookkeeping.

## `sources/llvm-project/llvm/test/MC/ELF/section-unique-err2.s`
Purpose: rejects negative unique section IDs. It specifically constrains parser/semantic validation for `unique, -1`, guarding ELF emitter assumptions about positive identifiers.

## `sources/llvm-project/llvm/test/MC/ELF/section-unique-err3.s`
Purpose: rejects overly large unique section IDs (`4294967295`). This protects ID range checks near `uint32_t` limits and prevents wraparound in section-keying logic.

## `sources/llvm-project/llvm/test/MC/ELF/section-unique-err4.s`
Purpose: checks strict comma parsing in `unique` syntax. It is a pure syntax regression test, useful because malformed parsing here could mis-tokenize later section attributes.

## `sources/llvm-project/llvm/test/MC/ELF/section-unique.s`
Purpose: end-to-end test for ELF `unique` sections across asm printing, object emission, symbol tables, data layout, and disassembly. Important items are repeated unique IDs `4294967293/4294967294` and `data` unique IDs `3/4`; integration role is section identity partitioning, with risk around coalescing same-ID sections and placing symbols/bytes in the wrong instance.

## `sources/llvm-project/llvm/test/MC/ELF/section.s`
Purpose: broad coverage for ELF `.section` parsing/defaulting: accepted names, default flags/types, note/unwind/exclude/link-order/group/large/LLVM-specific section types, quoting, and unique sections. It depends on both asm and obj output (`llvm-mc`, `llvm-readobj`, `FileCheck`) and serves as the main contract test for section metadata derivation; study notes are the many name-prefix defaults (`.text`, `.bss`, `.tbss`, `.rodata`) and link-order symbol-to-section mapping.

## `sources/llvm-project/llvm/test/MC/ELF/set.s`
Purpose: verifies `.set` absolute values and late aliasing after prior use in jumps or data directives. Important symbols are `kernbase`, `foo/bar`, and `foo2/bar2`; integration role is symbol value resolution and undefined target emission, with risk around retroactive alias updates.

## `sources/llvm-project/llvm/test/MC/ELF/size.s`
Purpose: checks `.size` evaluation from an expression involving `.` and another symbol alias. It is a focused symbol-table metadata test; risk is incorrect absolute-expression folding for ELF symbol size fields.

## `sources/llvm-project/llvm/test/MC/ELF/sleb.s`
Purpose: verifies signed LEB128 encoding bytes for several boundary values on ELF and Mach-O targets. Dependencies are `llvm-mc` plus `llvm-readobj`; integration role is target-independent data encoding, with study focus on sign-extension boundaries at `63/-64`, `64/-65`, and `8191/-8192`.

## `sources/llvm-project/llvm/test/MC/ELF/strtab-suffix-opt.s`
Purpose: checks string-table suffix sharing by comparing symbol-name offsets (`foobar`, `foo`, `bar`). It exercises ELF string table optimization rather than instruction semantics; risk is changed string deduplication affecting stable offsets or size.

## `sources/llvm-project/llvm/test/MC/ELF/subsection-if.s`
Purpose: tests subsection layout interaction with `.org`, especially when labels remain in one fragment versus when alignment splits them. The `ERR` path proves non-absolute `.org` expressions must fail; integration role is fragment/layout correctness, with risk around hidden section-fragment dependencies.

## `sources/llvm-project/llvm/test/MC/ELF/subsection.s`
Purpose: validates subsection numbering, ordering, `.previous`/`.pushsection` behavior, and error handling for invalid subsection expressions/ranges. It depends on object dumps and diagnostics; study notes are that subsection expressions must be assembly-time absolute and bounded in `[0,2147483647]`.

## `sources/llvm-project/llvm/test/MC/ELF/subtraction-error.s`
Purpose: ensures subtraction of symbols from different sections is diagnosed, not folded. This protects expression evaluation rules for relocatable differences and prevents incorrect absolute symbol creation.

## `sources/llvm-project/llvm/test/MC/ELF/symbol-binding-changed.s`
Purpose: checks legal and illegal symbol binding transitions among local/global/weak. Important cases are local→global error, global→weak warning, weak→local error, and idempotent repeated directives; risk is binding mutation rules diverging from GNU as.

## `sources/llvm-project/llvm/test/MC/ELF/symbol-names.s`
Purpose: stresses ELF symbol-name parsing/printing with `?`, quotes, and backslashes. Dependencies are `llvm-mc` and `llvm-objdump`; integration role is symbol lexer plus relocation display, with risk around escaping semantics and extension-only identifiers.

## `sources/llvm-project/llvm/test/MC/ELF/symver-err.s`
Purpose: negative coverage for `.symver` conflicts: multiple versions for one symbol and undefined default-version exports. It protects versioned symbol bookkeeping and ensures failures are diagnosed before relocation emission.

## `sources/llvm-project/llvm/test/MC/ELF/symver-msvc.s`
Purpose: ensures ELF-style symbol version parsing does not mis-handle MSVC C++ mangled names containing `@`. Integration role is Windows-ELF compatibility in MCJIT-style environments; risk is accidental version-suffix stripping on ordinary symbol names.

## `sources/llvm-project/llvm/test/MC/ELF/symver-pr23914.s`
Purpose: regression for versioned symbol spelling with `@@@` in a long name. It checks exact emitted symbol-name normalization and guards a previously broken corner case in `.symver` parsing.

## `sources/llvm-project/llvm/test/MC/ELF/symver-remove.s`
Purpose: tests `.symver ..., remove` behavior in asm printing and final symbol tables, including defined/undefined and multi-version cases. Integration role is removal of original names while preserving versioned exports; study note is that multiple versions on the same source symbol are merely documented, not rejected here.

## `sources/llvm-project/llvm/test/MC/ELF/symver-visibility.s`
Purpose: verifies visibility attributes survive versioning for undefined and defined symbols. Important directives are `.protected`, `.hidden`, and `.symver`; risk is losing ELF visibility bits during symbol-version alias creation.

## `sources/llvm-project/llvm/test/MC/ELF/symver.s`
Purpose: core `.symver` behavior test for defined vs undefined symbols, default versions, relocations, and alias creation. It depends on both reloc and symbol-table inspection; integration role is mapping original names to versioned names without breaking local section-relative references.

## `sources/llvm-project/llvm/test/MC/ELF/target-in-same-section.s`
Purpose: verifies same-section branch/call fixups are resolved statically only for local targets, while global/weak/ifunc targets still produce relocations. Important symbols are `global`, `weak`, `local`, `var`, `ifunc`; risk is over-folding relocations and changing linker semantics.

## `sources/llvm-project/llvm/test/MC/ELF/tls-i386.s`
Purpose: checks that all i386 TLS relocation syntaxes mark referenced symbols as `STT_TLS`. It is a symbol-classification test over many TLS modifiers, with risk around missing TLS type propagation on some relocation spellings.

## `sources/llvm-project/llvm/test/MC/ELF/tls.s`
Purpose: x86_64 counterpart to TLS symbol typing, also checking that a section with `T` flag gives a local TLS symbol (`foobar`). Integration role is TLS section flags plus relocation modifier semantics; risk is inconsistent TLS typing between defined and undefined symbols.

## `sources/llvm-project/llvm/test/MC/ELF/type-propagate.s`
Purpose: explores how symbol types propagate through aliases and arithmetic expressions, explicitly documenting LLVM-vs-GAS differences. Important symbols are `sym01`-`sym12`; study note is that aliases inherit type more aggressively than GAS in some forward-reference cases, which is a compatibility risk if behavior changes.

## `sources/llvm-project/llvm/test/MC/ELF/type.s`
Purpose: comprehensive ELF `.type` test covering accepted spellings, all major symbol types, and `.set` interactions with type precedence/incompatibility. Integration role is symbol metadata resolution; key risk is unintended type downgrades or invalid cross-kind merges (`TLS` vs `IFUNC`/`FUNC`).

## `sources/llvm-project/llvm/test/MC/ELF/uleb-ehtable.s`
Purpose: regression for `.uleb128` size/padding in exception-table-like layouts when large gaps and alignment interact. It depends on exact section bytes and protects assembler fragment sizing around `.balign` plus relocatable ULEB expressions.

## `sources/llvm-project/llvm/test/MC/ELF/uleb.s`
Purpose: checks unsigned LEB128 byte encodings, including multiple values on one directive line. It is target-independent encoding coverage mirrored on ELF and Mach-O; risk is off-by-one continuation-bit logic at `127/128` and `16383/16384`.

## `sources/llvm-project/llvm/test/MC/ELF/undef-temp.s`
Purpose: ensures an undefined temporary label (`.Lfoo`) is rejected. Integration role is symbol visibility/classification: temporaries cannot become ordinary undefined externals.

## `sources/llvm-project/llvm/test/MC/ELF/undef.s`
Purpose: documents which undefined and local symbols appear in the ELF symbol table, including hidden undefineds and local section symbols referenced from `.rodata`. Important symbols are `.Lsym8`, `sym6`, `hidden`, `undef`; risk is over-emitting private temporaries or mis-typing undefined objects.

## `sources/llvm-project/llvm/test/MC/ELF/undefined-directional.s`
Purpose: verifies diagnostics for unresolved directional labels (`1b`, `1f`, `2f`) and that `#line` directives rewrite reported filenames/line numbers. Integration role is parser symbol-resolution plus user-facing diagnostics.

## `sources/llvm-project/llvm/test/MC/ELF/version.s`
Purpose: tests `.version` note emission into an ELF `.note` section with correct lengths/padding. It is binary-layout sensitive and guards note-construction logic, especially string padding to 4-byte alignment.

## `sources/llvm-project/llvm/test/MC/ELF/warn-newline-in-escaped-string.s`
Purpose: warning-focused coverage for unterminated strings that span newlines across `.string`, `.ascii`, `.asciz`, `.file`, and `.cv_file`. Integration role is lexer recovery and diagnostic location accuracy; risk is either missing warnings or corrupting subsequent tokenization.

## `sources/llvm-project/llvm/test/MC/ELF/weak-diff.s`
Purpose: tests weak-symbol subtraction and relocation behavior, distinguishing resolvable weak differences from cases needing relocation on call. Important symbols are `f/g` and `f2/g2`; risk is folding expressions involving weak symbols too aggressively.

## `sources/llvm-project/llvm/test/MC/ELF/weak-relocation.s`
Purpose: ensures calls to weak symbols always produce relocations even when defined in the same section. This preserves linker override semantics and guards against incorrect local resolution.

## `sources/llvm-project/llvm/test/MC/ELF/weak.s`
Purpose: basic weak symbol emission test for undefined and defined weak symbols. Integration role is symbol-table ordering/binding/value assignment; study note is that defined weak `bar` lands after local data and gets nonzero value.

## `sources/llvm-project/llvm/test/MC/ELF/weakref-plt.s`
Purpose: checks that `.weakref bar,foo` makes `bar@PLT` reference the weak undefined target symbol `foo`. This is a small aliasing/relocation contract test.

## `sources/llvm-project/llvm/test/MC/ELF/weakref-reloc.s`
Purpose: verifies relocation targets after `.weakref`, distinguishing ordinary `zed@PLT` from alias `bar -> foo`. Risk is relocations accidentally naming the alias instead of the canonical target.

## `sources/llvm-project/llvm/test/MC/ELF/weakref.s`
Purpose: large behavioral matrix for `.weakref`: symbol-table suppression of aliases, when weak undefineds are emitted, alias-to-defined/global/local targets, and error cases including cycles. It is the main integration test for weakref resolution rules; study notes are the non-emission of alias names and explicit cycle detection.

## `sources/llvm-project/llvm/test/MC/ELF/x86_64-reloc-sizetest.s`
Purpose: regression ensuring a relocation addend that barely exceeds signed 32-bit immediate space is still encoded with the correct relocation kind/value. It protects x86_64 fixup-size checks near `0x80000000`.

## `sources/llvm-project/llvm/test/MC/ELF/zero.s`
Purpose: verifies `.zero` default fill byte and explicit fill value in emitted section data. Integration role is data directive lowering; risk is incorrect section growth or fill-byte selection.

## `sources/llvm-project/llvm/test/MC/GOFF/empty-goff.s`
Purpose: binary-format sanity test for emitting an otherwise empty GOFF object on z/OS. It checks raw header/end record bytes with `od`, so it guards low-level object writer record structure and version/arch fields.

## `sources/llvm-project/llvm/test/MC/Hexagon/J2_trap1_dep.s`
Purpose: documents disassembly differences for `trap1(#0)` across Hexagon v62 and v65 (`trap1(#0)` vs `trap1(r0,#0)`). Integration role is alias printing/encoding compatibility by architecture version.

## `sources/llvm-project/llvm/test/MC/Hexagon/JUMPR_MISC_SYSTEM.s`
Purpose: coverage for assorted Hexagon v73 system/control instructions and their encodings. It depends on `llvm-mc` plus `llvm-objdump`, and acts as a packed instruction/alias reference for trap, pause, cache, sync, and return opcodes.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/bundle_option.s`
Purpose: negative parser test for invalid packet bundle options after `}`. It protects packet-suffix syntax validation.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/cof_max1.s`
Purpose: checks packet checker rules around multiple branches and first-branch restrictions. Integration role is Hexagon packet legality enforcement; risk is allowing illegal branch combinations during scheduling/shuffle.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/endloop_branches.s`
Purpose: rejects mixing branch-like instructions with `:endloop0/1` hardware loop packets. It covers jump, call, and `dealloc_return`, guarding loop packet semantics.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/hvx_vshuff_vdeal.s`
Purpose: ensures HVX packet checking catches double modification when `vshuff`/`vdeal` implicitly write a source register already written in the packet. This is a register-def hazard regression.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/hvx_vshuff_vdeal_dup.s`
Purpose: similar hazard test for self-referential `vshuff(v0,v0,...)` and `vdeal(v1,v1,...)`. It protects implicit-def modeling for these instructions.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/newvalue_producers.s`
Purpose: negative matrix for invalid `.new` producers: absolute-set regs, double regs, auto-increment regs, FPU producers for jumps, predicate mismatches, and predicated/unconditional mismatches. It is central to Hexagon new-value packet semantics and diagnostics.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/newvalue_producers_pass.s`
Purpose: positive companion test showing valid scalar/vector `.new` producer-consumer combinations, including predicated and HVX forms. It demonstrates accepted producer classes and packet rewrites in disassembly.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/registers_readonly.s`
Purpose: verifies the checker rejects writes to read-only registers like `PC`. This guards architectural register access constraints.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_ax.s`
Purpose: packet-rule regression that `memw_locked` may only pair with allowed instruction classes. It ensures slot/type restrictions are enforced for mixed memory/FPU packets.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_no_slot1_store.s`
Purpose: tests detailed slot diagnostics when a packet would require a store in forbidden slot 1. Important integration point is the checker’s explanatory notes before the final slot error.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_no_slot1_store_pass.s`
Purpose: positive variant proving a similar packet without the store is legal. It helps isolate the slot-1 store rule from general packet-size rules.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_slot1_aok.s`
Purpose: negative slot-combination test for `dczeroa`, which requires an ALU instruction in slot 1. Risk is incorrect slot assignment/shuffling letting illegal packets pass.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/restrict_slot1_aok_pass.s`
Purpose: positive control for the `dczeroa` slot-1 rule. It shows the checker accepts the intended ALU-in-slot-1 arrangement.

## `sources/llvm-project/llvm/test/MC/Hexagon/PacketRules/solo.s`
Purpose: enforces `isSolo` instruction semantics using `brkpt` in a multi-instruction packet. This is a straightforward packet exclusivity regression.

## `sources/llvm-project/llvm/test/MC/Hexagon/align-leb128.s`
Purpose: shows that late packet alignment must not break LEB128 relocations derived from label differences. It combines `.align`, `.size`, `.word`, and `.uleb128`; risk is section-final padding invalidating earlier variable-length encodings.

## `sources/llvm-project/llvm/test/MC/Hexagon/align.s`
Purpose: broad Hexagon alignment test for packet-sized NOP padding, `.align`, `.p2align`, `.falign`, packet boundaries, labels, and non-paddable solo instructions. Integration role is assembler layout plus packet filler generation; study note is the “don’t search backwards across labels” rule.

## `sources/llvm-project/llvm/test/MC/Hexagon/arch-support.s`
Purpose: checks ELF header flags for many `-mv*` architectures plus default selection, and confirms resulting objects still disassemble. It is a target-configuration contract test for architecture version propagation into ELF flags.

## `sources/llvm-project/llvm/test/MC/Hexagon/asm-parser-transforms.s`
Purpose: targeted coverage for parser-time instruction rewriting: table-index width adjustments, signed multiply immediate mapping, rounded ASR forms, register-pair transfer normalization, and boundscheck hi/lo selection. Integration role is HexagonAsmParser canonicalization before encoding.

## `sources/llvm-project/llvm/test/MC/Hexagon/asm-parser-vrcmpys.s`
Purpose: parser transform test for `vrcmpys` family, especially odd/even register mapping to `:hi`/`:lo` variants and accumulate forms. It guards register-pair interpretation logic.

## `sources/llvm-project/llvm/test/MC/Hexagon/asmMap.s`
Purpose: very large mapping test for assembler aliases to canonical Hexagon opcodes across loads, stores, predication, new-value stores, transformed compares, table-index aliases, vrcmpys, etc. It is a dense integration surface for parser aliasing; study notes are that many user spellings intentionally normalize to different printed mnemonics.

## `sources/llvm-project/llvm/test/MC/Hexagon/audio.s`
Purpose: verifies audio extension instructions are accepted only with `hexagonv67t` or explicit `+audio`, and rejected otherwise. This is a feature-gating test over `clip`, `cround`, `vclip`, `cmpyiw`, and `cmpyrw`.

## `sources/llvm-project/llvm/test/MC/Hexagon/branch-relax-far.s`
Purpose: tests relaxation of short conditional branches to extended forms when the target is far away. Integration role is backend fixup/relaxation, with risk around missing `immext` insertion for B15/B13-style branches.

## `sources/llvm-project/llvm/test/MC/Hexagon/bug15961.s`
Purpose: regression ensuring only the `jumpr:nt` form duplexes and `jumpr:t` remains non-duplex when appropriate. It protects instruction selection/compounding correctness.

## `sources/llvm-project/llvm/test/MC/Hexagon/bug18767.s`
Purpose: negative regression for packet over-subscription involving a loop setup packet. It ensures the assembler reports “out of slots” rather than mis-encoding.

## `sources/llvm-project/llvm/test/MC/Hexagon/bug20416.s`
Purpose: architecture-specific packet legality regression: an HVX packet fails on v60 but passes on v62 due to itinerary differences. This is a subtarget scheduling/packet-checking boundary test.

## `sources/llvm-project/llvm/test/MC/Hexagon/bug24609.s`
Purpose: verifies a packet containing compare and `dealloc_return:t` prints/encodes correctly. It is a focused parser/checker regression for predicated dealloc-return in packets.

## `sources/llvm-project/llvm/test/MC/Hexagon/bug28416.s`
Purpose: regression for compounding `r0 = r6` with `jump ##undefined` into the right jump-set-register form while keeping other packet instructions valid. Risk is unsafe compound formation across relocatable jumps.

## `sources/llvm-project/llvm/test/MC/Hexagon/bug_28748.s`
Purpose: documents that compounding all possible instructions is not always legal; the assembler must choose a valid shuffle over maximum code-size reduction. It tests packet compounding heuristics.

## `sources/llvm-project/llvm/test/MC/Hexagon/c4_newval.s`
Purpose: negative test for invalid `.new` predicate use when `P0` was not validly produced, plus duplicate predicate-register modifications. It protects special register/new-value tracking.

## `sources/llvm-project/llvm/test/MC/Hexagon/capitalizedEndloop.s`
Purpose: parser/printer test that `:ENDLOOP*` and mixed-case forms normalize to lowercase output. Integration role is directive spelling tolerance for hardware loop markers.

## `sources/llvm-project/llvm/test/MC/Hexagon/checker-solo-cof-slots.s`
Purpose: compact HexagonMCChecker coverage for hardware-loop-plus-branch conflicts and generic out-of-slots packets. It is a good study entry for two high-level packet legality rules.

## `sources/llvm-project/llvm/test/MC/Hexagon/cmpyrw.s`
Purpose: single-instruction acceptance/printing test for an audio feature mnemonic under `hexagonv67t`. It mainly guards mnemonic exposure in objdump.

## `sources/llvm-project/llvm/test/MC/Hexagon/common-redeclare.s`
Purpose: ensures redeclaring the same `.common` symbol identically is accepted and yields one common symbol entry. It guards idempotent common-symbol handling.

## `sources/llvm-project/llvm/test/MC/Hexagon/data-directives-invalid.s`
Purpose: negative coverage for integer range checking on `.byte`/`.half`/`.short`/`.word`/`.long`/`.8byte` aliases. Integration role is directive literal validation across size classes.

## `sources/llvm-project/llvm/test/MC/Hexagon/data-directives-valid.s`
Purpose: positive counterpart validating endianness and accepted aliases for sized data directives. It checks exact `.data` bytes, so it is both parser and emitter coverage.

## `sources/llvm-project/llvm/test/MC/Hexagon/dcfetch-symbol.s`
Purpose: negative test that `dcfetch` does not accept a symbolic immediate offset in that form. It protects operand-kind validation for a system instruction.

## `sources/llvm-project/llvm/test/MC/Hexagon/dcfetch.s`
Purpose: validates packet shuffling with `dcfetch` and a historical legal packet involving loop setup, loads, HVX align, and `DCFETCH`. Integration role is packetizer legality rather than encoding alone.

## `sources/llvm-project/llvm/test/MC/Hexagon/dealloc-return-jump.s`
Purpose: rejects duplex/double-jump style packets involving `dealloc_return`. It protects control-flow packet restrictions specific to this return instruction.

## `sources/llvm-project/llvm/test/MC/Hexagon/decode_acc_type.s`
Purpose: extensive disassembly test for memory-access syntax variants, predicates, `.new`, absolute `##` addressing, and accumulator-related decoding choices. It primarily guards pretty-print decisions and parser/decoder agreement on many memory op forms.

## `sources/llvm-project/llvm/test/MC/Hexagon/directive-attribute-err.s`
Purpose: negative parser coverage for Hexagon `.attribute` directives: unknown tag names, non-constant tags, wrong value kinds, and missing commas. Integration role is build-attribute syntax validation.

## `sources/llvm-project/llvm/test/MC/Hexagon/directive-attribute.s`
Purpose: positive `.attribute` emission test, checking the `.hexagon.attributes` payload via `llvm-readelf -A`. Important tags are arch, cabac, hvx_arch, and hvx_qfloat; risk is malformed attribute-section encoding.

## `sources/llvm-project/llvm/test/MC/Hexagon/directives-falign-subsection.s`
Purpose: lightweight directive test for `.falign` inserting fetch-boundary padding and `.subsection` switching code placement. It bridges parser directives with final packet layout.

## `sources/llvm-project/llvm/test/MC/Hexagon/dis-duplex-p0.s`
Purpose: checks duplex disassembly formatting, especially `p0.new` predicate uses rendered on one line. Integration role is objdump pretty-printing of duplex packets.

## `sources/llvm-project/llvm/test/MC/Hexagon/double-vector-producer.s`
Purpose: encodes an HVX packet with double-vector producer plus `.new` vector store and checks raw bytes. It is a packet encoding regression for multi-def HVX scenarios.

## `sources/llvm-project/llvm/test/MC/Hexagon/duplex-addi-global-imm.s`
Purpose: ensures a packet with `add(r0,##g)` and `r1=#0` duplexes correctly despite a global relocation immediate. Risk is relocatable immediates blocking legal compounding.

## `sources/llvm-project/llvm/test/MC/Hexagon/duplex-registers.s`
Purpose: verifies duplex encoding for two `memuh` loads using high-numbered registers. It is a small regression around duplex register-class constraints.

## `sources/llvm-project/llvm/test/MC/Hexagon/elf-flags.s`
Purpose: focused ELF header flag test for selected Hexagon CPUs (`v5`, `v55`, `v60`, `v62`). It overlaps `arch-support.s` but keeps a narrower smoke test for object writer flags.

## `sources/llvm-project/llvm/test/MC/Hexagon/elf-reloc-variants.s`
Purpose: exercises Hexagon ELF relocation selection for GOT, IE-GOT, TPREL, and PCREL forms. Integration role is `HexagonELFObjectWriter::getRelocType()` coverage, with risk around choosing the wrong paired relocation family.

## `sources/llvm-project/llvm/test/MC/Hexagon/empty_asm.s`
Purpose: verifies empty `{}` packets are not printed in asm output while surrounding barriers still form packets. This is a parser/printer normalization test.

## `sources/llvm-project/llvm/test/MC/Hexagon/equ.s`
Purpose: negative regression for redefining a symbol through `.equ`, `.set`, and `.equiv`. It protects symbol mutability rules on Hexagon assembler directives.

## `sources/llvm-project/llvm/test/MC/Hexagon/ext-callt-rel.s`
Purpose: checks relocations for predicated `call foo` use the expected extended PC-relative relocation pair. This is a small relocation-kind contract test.

## `sources/llvm-project/llvm/test/MC/Hexagon/extender.s`
Purpose: broad coverage for `immext` insertion and GP-relative vs absolute addressing across many load/store forms and new-value stores. Integration role is immediate-range lowering and instruction selection; study note is the repeated contrast between `##1024056` and `GP + #56`.

## `sources/llvm-project/llvm/test/MC/Hexagon/extensions/v67_hvx.s`
Purpose: auto-generated exhaustive acceptance/disassembly corpus for v67 HVX instructions and aliases. It is a very wide surface-area regression for encoding tables, parser aliases, predicates, memory forms, and feature-specific mnemonics; study use is as a reference catalog rather than hand-authored logic.

## `sources/llvm-project/llvm/test/MC/Hexagon/extensions/v67t_audio.s`
Purpose: auto-generated exhaustive corpus for v67t audio instructions and encodings. It complements `audio.s` by covering the full instruction family once the feature is enabled.

## `sources/llvm-project/llvm/test/MC/Hexagon/fixups.s`
Purpose: tests Hexagon fixup encoding and branch destination changes before and after large `.org` gaps, including inserted extenders. It guards relocation/fixup rewriting as distances grow.

## `sources/llvm-project/llvm/test/MC/Hexagon/got.s`
Purpose: focused relocation test for `foo@GOT` memory access. Integration role is GOT relocation emission and paired relocation generation.

## `sources/llvm-project/llvm/test/MC/Hexagon/gprel-shflag.s`
Purpose: parser/printer test for the Hexagon-specific small-data section flag `s`. It ensures `.section .sdata,"aws",@progbits` round-trips.

## `sources/llvm-project/llvm/test/MC/Hexagon/guest.s`
Purpose: verifies guest/system register names and packet use of guest registers/new-value stores on v62. Integration role is register alias tables plus packet legality for special registers.

## `sources/llvm-project/llvm/test/MC/Hexagon/hex-immediates.s`
Purpose: checks objdump prints large immediates in hex with correct sign formatting. It is a display-layer regression rather than encoding logic.

## `sources/llvm-project/llvm/test/MC/Hexagon/hexagon_attributes.s`
Purpose: end-to-end test for auto-generated Hexagon build attributes based on enabled features and for objdump feature autodetection from that section. Important tags are arch/hvx/hvx_ieeefp/hvx_qfloat/zreg/audio/cabac; risk is missing or non-additive attribute synthesis.

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-double-implies-hvx.s`
Purpose: verifies enabling double-length HVX implies base HVX sufficiently for disassembly. It protects feature dependency wiring.

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-nv-pair-reverse.s`
Purpose: checks `.new` vector store selection from reversed HVX pair defs (`V4:5`) can target either half correctly. Integration role is pair-lane mapping in new-value consumers.

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-swapped-regpairs-alias-neg.s`
Purpose: negative coverage for swapped HVX register-pair defs causing duplicate modification and for unused `.tmp` warnings. It stresses alias handling when architectural pair order is reversed.

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-swapped-regpairs.s`
Purpose: positive/negative matrix for swapped HVX register-pair syntax, including architecture gating on v65 and `.new`/`.tmp` interactions. It is the main contract test for WR0/WR1-style swapped pair support.

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-tmp-accum-no-erros.s`
Purpose: positive tests showing `.tmp` loads may coexist with accumulations or other uses when the accumulated destination is different. This narrows the constraint enforced by the next negative test.

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-tmp-accum.s`
Purpose: rejects packets that accumulate into the same vector register marked `.tmp` in the packet. It protects a subtle HVX temporary-register hazard rule.

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx_cur_alias.s`
Purpose: ensures `.cur` load aliases do not spuriously warn when the loaded vector participates in another valid packet use. Integration role is `.cur` liveness/use tracking.

## `sources/llvm-project/llvm/test/MC/Hexagon/iconst.s`
Purpose: checks `iconst(#a)` emits the expected relocation (`R_HEX_27_REG`) and disassembly. This is a narrow relocation-plus-alias regression.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/alu32_alu.s`
Purpose: encoding reference for core Hexagon ALU32/ALU instructions: add/sub, bitwise ops, sign/zero extend, immediates, transfer, and vector-halfword ops. Integration role is table-driven opcode coverage against the ISA manual.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/alu32_perm.s`
Purpose: encoding reference for ALU32/PERM operations such as combine, mux, shifts by 16, and pack. It serves as a canonical opcode test set for permutation-style ALU instructions.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/alu32_pred.s`
Purpose: large encoding matrix for predicated ALU operations, compare instructions, and new-predicate variants. It is a dense contract for predicate-bit placement and predicated opcode families.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/cr.s`
Purpose: encoding coverage for control-register and predicate logic instructions: loops, pipelined loops, predicate reductions/combinators, `add(pc,...)`, and user control register transfers. Integration role is CR opcode verification.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/j.s`
Purpose: extensive encoding matrix for direct calls/jumps, compare-and-jump new-value forms, register-value-conditioned jumps, and combined transfer+jump packets. It is a core control-flow encoding reference with many predicate/new-value permutations.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/jr.s`
Purpose: encoding reference for indirect control flow: `callr`, `hintjr`, `jumpr`, and predicated/new-predicate variants. It complements `instructions/j.s` for register-target control flow.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/ld.s`
Purpose: very broad encoding suite for Hexagon loads, conditional loads, FIFO loads, unpacking loads, post-increment/circular/bit-reversed addressing, and dealloc/dealloc_return. It is a major ISA-reference test for memory read forms and stack/return instructions.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/memop.s`
Purpose: encoding coverage for memory read-modify-write operations on byte/halfword/word locations with register and immediate operands. It validates MEMOP opcode families.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/nv_j.s`
Purpose: encoding matrix for new-value register-conditioned jumps over many compare forms and immediates. Integration role is NV/J instruction family coverage and new-value compare lowering.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/nv_st.s`
Purpose: exhaustive encoding tests for new-value stores (`memb/memh/memw`) with many addressing modes and predicate combinations. It is the main reference for NV/ST instruction encodings.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/st.s`
Purpose: broad encoding suite for ordinary stores, conditional stores, immediate stores, post-increment/circular/absolute forms, and `allocframe`. It complements `ld.s` and `nv_st.s` as the core store-side ISA reference.

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/system_user.s`
Purpose: encoding reference for system/user instructions such as locked loads/stores, barriers, cache ops, trace, `l2fetch`, `pause`, `trap0`, and `trap1`. Integration role is validation of privileged/system instruction tables and some alias printing (`trap1(#253)` vs explicit `r0`).
