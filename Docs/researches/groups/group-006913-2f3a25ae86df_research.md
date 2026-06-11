## `sources/llvm-project/llvm/test/MC/ELF/align-bss.s`
Validates local common symbol emission into `.bss`: `.local foo` plus `.comm foo,2048,16` must create a `SHT_NOBITS` section with `Size: 2048` and `AddressAlignment: 16`. It exercises ELF section synthesis in `llvm-mc`; the main risk is brittleness around section offset/alignment policy, but it is a clean study case for how `.comm` drives `.bss` layout.

## `sources/llvm-project/llvm/test/MC/ELF/align-nops.s`
Checks that `.align 8` in executable `.text` gets optimal Pentium Pro NOP padding (`0F1F4000`), while `.data` uses literal fill bytes and zero-fill semantics instead. Dependencies are x86 backend codegen choices (`-mcpu=pentiumpro`) plus ELF section flags; this is a regression guard for section-sensitive alignment fill behavior.

## `sources/llvm-project/llvm/test/MC/ELF/align-size.s`
Confirms alignment padding contributes to section size: `.zero 4` then `.align 8` must leave `.text` at size 8. It is a minimal layout test for fragment sizing; if alignment accounting changes, this file catches silent section-size regressions.

## `sources/llvm-project/llvm/test/MC/ELF/align-text.s`
Verifies that an explicit `.text` directive does not inject alignment by itself; two one-byte zeros around `.text` still produce a 2-byte section. Important configuration is the default `.text` alignment remaining 4 while content size stays 2, showing section alignment metadata is distinct from inserted padding.

## `sources/llvm-project/llvm/test/MC/ELF/align-zero.s`
A parser acceptance test: `.align 0` must assemble without error. Its integration role is small but useful, documenting that zero alignment is legal input rather than a rejected corner case.

## `sources/llvm-project/llvm/test/MC/ELF/align.s`
Ensures switching to `.rodata` and aligning there does not retroactively increase `.text` alignment or size. The visible dependency is section switching plus per-section alignment tracking; this is a good study note for “alignment belongs to the current section only.”

## `sources/llvm-project/llvm/test/MC/ELF/bad-expr.s`
Negative test for invalid relocation/subtraction expressions: `x-__executable_start` and `bar - foo@got` must be rejected. It targets expression classification in the ELF assembler; the risks are diagnostic wording and source locations, which this file intentionally freezes.

## `sources/llvm-project/llvm/test/MC/ELF/bad-expr2.s`
Checks that `call foo - bar` across different sections cannot be represented and must error. This is a focused regression for cross-section difference handling in instruction operands.

## `sources/llvm-project/llvm/test/MC/ELF/bad-expr3.s`
Same class as `bad-expr2.s`, but for a data directive: `.long foo - bar` across sections is illegal. Together these two files distinguish instruction and data-expression diagnostics while covering the same underlying section-difference restriction.

## `sources/llvm-project/llvm/test/MC/ELF/bad-relocation.s`
Rejects an unknown x86 relocation variant: `.Lfoo@BADRELOC`. It is purely parser/variant validation for target-specific suffixes.

## `sources/llvm-project/llvm/test/MC/ELF/bad-section.s`
Confirms `.section "foo"-bar` is not accepted, matching GNU as behavior. This protects the section-directive grammar from accidentally treating expressions after quoted names as legal.

## `sources/llvm-project/llvm/test/MC/ELF/basic-elf-32.s`
A smoke test for 32-bit ELF object emission: function symbol typing, mergeable string sections, relocations in `.rel.text`, and symbol table contents for `main`/`puts`. It integrates x86 code emission, ELF relocation choice (`R_386_32`, `R_386_PC32`), and basic section/symbol metadata; useful as a compact end-to-end object layout example.

## `sources/llvm-project/llvm/test/MC/ELF/basic-elf-64.s`
64-bit counterpart to the previous file, expanded to stress many branch mnemonics and relocation kinds including `R_X86_64_GOTPCREL` and repeated `R_X86_64_PLT32`. It is a broad integration test for x86-64 relocation selection, symbol typing, and `.rela.text` encoding; the large relocation block makes it a strong regression net for mnemonic aliases and addend conventions.

## `sources/llvm-project/llvm/test/MC/ELF/bracket-exprs.s`
Exercises bracketed assembler expressions inside `.if`, including nested brackets and bitwise/arithmetic evaluation. This is parser/evaluator coverage rather than ELF-specific semantics, but it lives here because the GNU-style assembler front end is shared.

## `sources/llvm-project/llvm/test/MC/ELF/bracket.s`
Negative parser test for mismatched bracket/parenthesis delimiters in expressions used by `.size`. The important behavior is precise error recovery and source location reporting.

## `sources/llvm-project/llvm/test/MC/ELF/call-abs.s`
Checks that `calll 42` in i386 emits a relocation entry with symbol `-` and `R_386_PC32`. It captures how absolute call immediates are normalized into relocation form instead of being treated as fully resolved constants.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-adjust-cfa-offset.s`
Validates `.cfi_adjust_cfa_offset` both in assembly pretty-printing and in raw `.eh_frame` bytes/relocations, including multiple procedures. Key symbols are the implicit FDEs in `.eh_frame` and `.rela.eh_frame`; this is a precise encoding regression for DW_CFA offset delta accumulation.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-advance-loc2.s`
Forces a large PC advance (`.zero 255`) so the frame encoder must choose `cfi_advance_loc2`-style encoding. It is a good micro-test for DWARF CFA opcode size selection.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-b-key-frame.s`
AArch64-only test for `.cfi_b_key_frame`, expecting augmentation string `"zRB"` in the DWARF output. Integration role: verifies target-specific unwind augmentation for branch-protection metadata.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-def-cfa-offset.s`
Checks encoding of `.cfi_def_cfa_offset` transitions in `.eh_frame` plus relocation back to `.text`. It is a baseline CFA-offset test that other CFI files build on conceptually.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-def-cfa-register.s`
Tests register-number normalization for `.cfi_def_cfa_register 6`, which pretty-prints as `%rbp` and encodes `DW_CFA_def_cfa_register`. It couples parser register aliases with DWARF register mapping.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-def-cfa.s`
Verifies combined `.cfi_def_cfa 7, 8` encoding and `.eh_frame` section shape. It is the direct test for the full “base register + offset” directive rather than its split forms.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-escape.s`
Ensures raw `.cfi_escape` bytes are preserved and round-trip in assembly output. This is important because escape directives bypass higher-level validation; the risk is silent rewriting or re-encoding.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-fde-encoding.s`
Targets `.debug_frame` generation rather than `.eh_frame`, checking exact bytes after `.cfi_sections .debug_frame`. It is useful study material for the structural differences between debug-frame and eh-frame encodings.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-label.s`
Tests `.cfi_label` symbol creation inside `.eh_frame`, symbol visibility (`local`, `global`), ordering in the CFI stream, and several misuse diagnostics. Integration-wise it spans assembler symbol table handling plus DWARF frame instruction stream labeling; the main risk is duplicate-symbol and scope handling.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-large-model.s`
Verifies large-code-model unwind section encoding on x86-64 and PowerPC64LE, showing different `.eh_frame` section types/contents. It depends on target-specific unwind formats and is a strong regression check for 64-bit address fields becoming zeroed placeholders in large model.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-llvm-def-cfa-aspace-errors.s`
Negative test for malformed `.cfi_llvm_def_aspace_cfa` syntax: bad register, missing commas, non-absolute expressions, trailing comma. It documents parser expectations for LLVM-specific address-space CFA directives.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-llvm-def-cfa-aspace.s`
Positive test for `.cfi_llvm_def_aspace_cfa %rcx, 0, 6`, checking assembly emission and exact `.eh_frame` bytes. Integration role: validates LLVM extension encoding rather than standard DWARF directives.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-offset.s`
Exercises `.cfi_offset` with regular, flags, and segment-base pseudo-registers, then checks both raw bytes and `llvm-objdump --dwarf=frames` decoding. This is a good reference for register-number mapping beyond general-purpose registers.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-reg.s`
Round-trip test that numeric and textual register forms in `.cfi_offset` normalize to canonical assembly names (`%rbp`, `%rsi`, `%rbx`). It is mainly a parser/pretty-printer consistency check.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-register-pair.s`
AMDGPU-specific test for `.cfi_llvm_register_pair`, validating emitted `.eh_frame` bytes and relocation type `R_AMDGPU_REL32`. It covers target-specific unwind extensions for split/pair register state.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-register.s`
Checks `.cfi_register %rbp, %rax` encoding and pretty-printing. This is the direct regression for DW_CFA_register emission.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-rel-offset.s`
Tests `.cfi_rel_offset` after explicit CFA state changes, ensuring relative offsets are translated correctly as CFA context evolves. It is more integration-heavy than `cfi-rel-offset2.s` because it composes multiple CFI directives before and after the relative-offset operations.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-rel-offset2.s`
Minimal `.cfi_rel_offset` test with default CFA assumptions. It isolates the bare encoding path without intervening state updates.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-remember.s`
Validates `DW_CFA_remember_state` / `DW_CFA_restore_state` emission. It is a compact test of stack-based unwind-state snapshots inside an FDE.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-restore-extended.s`
Checks that `.cfi_restore` supports register numbers above 63 by emitting `DW_CFA_restore_extended` for register 89 while still using the compact form for `%rbp`. It specifically guards the threshold between compact and extended encodings.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-restore.s`
Baseline `.cfi_restore %rbp` test, validating `.eh_frame` bytes and relocation. It is the simple counterpart to the extended-register case.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-return-column.s`
Ensures `.cfi_return_column` affects CIE generation and deduplication: one CIE with return column 0, another with 65, and no third duplicate for the repeated 65 case. This is a useful integration test for CIE caching policy.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-same-value.s`
Checks `.cfi_same_value` encoding and pretty-print normalization from register number `6` to `%rbp`. It protects a small but important DW_CFA opcode path.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-scope-errors.s`
Negative coverage for CFI scope rules: directives outside a frame, nested `.cfi_startproc`, and unfinished frames at EOF. The integration role is robustness and crash prevention in scope tracking.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-scope-errors2.s`
A narrower no-crash regression for two `.cfi_startproc` directives without closing the first. It overlaps with the previous file but specifically documents D51695 behavior.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sections-empty.s`
Checks that empty `.cfi_sections` disables both `.eh_frame` and `.debug_frame`, and causes subsequent `.cfi_startproc`/`.cfi_endproc` to be ignored. This is effectively configuration-state coverage for unwind section selection.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sections.s`
Validates `.cfi_sections .debug_frame` across 32/64-bit and DWARF versions 2/3/4, including exact section contents. It is one of the more important integration tests for version-dependent frame-section encoding.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-cfi-escape-diagnostics.s`
Under `--gsframe`, verifies that certain `.cfi_escape` forms are unrepresentable in SFrame and therefore produce warnings and no FDEs. Dependencies are x86-64 SFrame support and the translator from DWARF-ish CFI to SFrame model.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-cfi-escape.s`
Positive complement to the previous file: acceptable `.cfi_escape` patterns must still allow SFrame FDE generation, yielding three FDEs. This shows SFrame ignores only semantically problematic escapes, not all raw escapes.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-encoding.s`
Exercises SFrame FRE address-width selection (`Addr1`, `Addr2`, `Addr4`) at boundary conditions using aligned function starts and controlled `.fill` sizes. It is highly implementation-specific and valuable for understanding compact SFrame layout decisions.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-errors.s`
Negative SFrame tests: non-default return-address register, CFA offset changes without base register, and CFA based on a non-SP/FP register must prevent FDE/FRE generation. It documents the subset of CFI that SFrame can represent.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-fre-cases.s`
Large SFrame behavioral test covering FRE offset-size class changes, ignored “uninteresting” directives, register restore effects, and remember/restore state semantics. This is the densest SFrame study file in the set and maps individual CFI directives onto SFrame row generation rules.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe.s`
General SFrame smoke test for `.cfi_sections .sframe`, FDE/FRE counts, and the top-level section header/function index structure. It establishes the overall object model before the more detailed SFrame tests dig into edge cases.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-signal-frame.s`
Checks that `.cfi_signal_frame` causes a distinct CIE augmentation (`zRS`) and results in separate FDE/CIE records for signal and non-signal procedures. Important integration role: signal-frame unwinding metadata changes are encoded at the CIE level.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-startproc-pushsection.s`
Verifies nested `.pushsection` / `.popsection` interactions with multiple simultaneous `.cfi_startproc` scopes, each tied to a different text section. This is mostly about section-stack correctness combined with unwind-frame bookkeeping.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-undefined.s`
Checks `.cfi_undefined %rbp` encoding and exact `.eh_frame` bytes. It covers the DW_CFA_undefined path.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-vector-offset.s`
AMDGPU-specific test for `.cfi_llvm_vector_offset`, validating encoded vector-register unwind metadata and relocation to `.text`. It covers non-standard wide-register unwind descriptions.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-vector-registers.s`
Another AMDGPU unwind extension test, this time for `.cfi_llvm_vector_registers` with gfx908. It documents how grouped vector register ranges are serialized into `.eh_frame`.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-window-save.s`
Tests `.cfi_window_save` emission even on x86-64, noting SPARC would be the more natural target but MC coverage exists here. The file is mainly a DW_CFA opcode regression test.

## `sources/llvm-project/llvm/test/MC/ELF/cfi-zero-addr-delta.s`
Ensures no `DW_CFA_advance_loc 0` is emitted when remember/restore state occurs without PC movement. This guards a subtle encoder bug around redundant location advances.

## `sources/llvm-project/llvm/test/MC/ELF/cfi.s`
Comprehensive unwind metadata test for many `.cfi_personality` encodings, `.cfi_lsda`, mixed augmentation strings, relocation kinds/sizes, and parser errors for `.cfi_sections`, `.cfi_startproc`, and `.cfi_endproc`. It is a central integration test for CFI personality/LSDA handling across numerous DW_EH_PE encodings.

## `sources/llvm-project/llvm/test/MC/ELF/cgprofile-error.s`
Negative test for `.cg_profile` referencing an undefined temporary symbol. It fixes a user-facing diagnostic for call-graph profile metadata emission.

## `sources/llvm-project/llvm/test/MC/ELF/cgprofile.s`
Exercises `.cg_profile` section generation, relocation section shape, symbol handling for quoted/global/local names, and readback via `--cg-profile`. Integration role: validates LLVM’s custom `SHT_LLVM_CALL_GRAPH_PROFILE` metadata pipeline end to end.

## `sources/llvm-project/llvm/test/MC/ELF/comdat-declaration-errors.s`
Rejects malformed COMDAT section declarations: invalid group name and invalid linkage token. It is parser validation for `.section ...,"G",...,...,comdat`.

## `sources/llvm-project/llvm/test/MC/ELF/comdat-name-number.s`
Shows numeric COMDAT signatures are allowed and preserved in section-group metadata. This is useful because many COMDAT examples use identifiers only.

## `sources/llvm-project/llvm/test/MC/ELF/comdat-reloc.s`
Checks that a relocation section associated with a COMDAT member (`.rela.text.world`) is itself marked `SHF_GROUP` and listed in the group descriptor. It validates ELF group propagation to companion relocation sections.

## `sources/llvm-project/llvm/test/MC/ELF/common-error1.s`
Negative test: a common symbol defined by `.comm` cannot be used in a `.set` assignment expression afterward. This protects symbol-kind invariants for common symbols.

## `sources/llvm-project/llvm/test/MC/ELF/common-error2.s`
Same underlying rule as the previous file, but with `.set` before `.comm`, proving deferred resolution still rejects common-symbol arithmetic. Together they test both declaration orders.

## `sources/llvm-project/llvm/test/MC/ELF/common-error3.s`
Checks redeclaration of a common symbol with different size is rejected instead of crashing. It is a robustness regression for symbol redefinition diagnostics.

## `sources/llvm-project/llvm/test/MC/ELF/common-redeclare.s`
Positive case for identical repeated `.comm C,4,4`, which must be accepted and keep the symbol as `OBJECT GLOBAL DEFAULT COM`. It defines the idempotent redeclare behavior.

## `sources/llvm-project/llvm/test/MC/ELF/common.s`
Broad coverage for `.comm` semantics: local vs global binding, directive-order independence, interaction with prior code references, explicit `.type`, and local common allocation into `.bss`. This is a key reference file for how LLVM models common symbols versus gas-like late `.bss` placement.

## `sources/llvm-project/llvm/test/MC/ELF/common2.s`
Demonstrates LLVM’s eager local-common placement: `.comm vimvardict,1,8` affects `.bss` size before later `.zero`/`.align`, producing size 8 instead of gas’s 9. Good study note for layout-order differences between assemblers.

## `sources/llvm-project/llvm/test/MC/ELF/comp-dir.s`
Tests debug compilation directory selection via `-fdebug-compilation-dir` and via `PWD` symlink behavior when `-g` is enabled. It integrates command-line debug-path configuration with DWARF `DW_AT_comp_dir`.

## `sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zlib-unavailable.s`
Negative option test: requesting `-compress-debug-sections=zlib` without zlib support must fail with a specific message. This is build-configuration coverage, not assembler semantics per se.

## `sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zlib.s`
Comprehensive zlib compression test for `.debug_*` sections: only sufficiently large debug sections should be compressed, flags must reflect `SHF_COMPRESSED`, non-debug sections stay uncompressed, and `.debug_str` must round-trip through dwarfdump. It ties together assembler emission, ELF compressed section headers, and DWARF consumer compatibility.

## `sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zstd-unavailable.s`
Parallel to the zlib-unavailable case, but for zstd. It protects the user-facing failure mode when LLVM lacks zstd support.

## `sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zstd.s`
zstd counterpart to the zlib test, with explicit checks for `ELFCOMPRESS_ZSTD`, compression-threshold behavior, and full decompression round-trip equivalence. It is especially useful for seeing how section-header overhead affects whether compression is worthwhile.

## `sources/llvm-project/llvm/test/MC/ELF/crel-32.s`
Tests CREL emission on 32-bit big-endian ARM, where `-crel` forces RELA-like encoded relocation data even though ARM usually uses REL. It covers architecture-sensitive relocation section typing and addend display.

## `sources/llvm-project/llvm/test/MC/ELF/crel.s`
A richer CREL test on x86-64, plus AArch64 big-endian verification, covering multiple sections, packed CREL encodings, offset/type/addend deltas, and section-local targets. This is the main study file for LLVM’s CREL format behavior.

## `sources/llvm-project/llvm/test/MC/ELF/debug-file-options.s`
Checks DWARF v5 `.file` options `md5` and `source`, including deduplication of directory/name strings in `.debug_line_str`. It documents the extended file-table syntax and its encoded outputs.

## `sources/llvm-project/llvm/test/MC/ELF/debug-hash-file-empty-dwarf.s`
Verifies that even when no DWARF DIEs are emitted, the debug line table still records the preprocessor-style `# 1` main file, and that `-fdebug-prefix-map` rewrites it. The integration role is debug path tracking independent of full CU generation.

## `sources/llvm-project/llvm/test/MC/ELF/debug-hash-file.s`
Tests `# 1 "/path/file"` handling for DWARF v4 and v5, both in compile-unit attributes and line tables, with and without `-fdebug-prefix-map`. It is a good reference for the version-dependent difference between split directory/name tables and v5’s full-path file entry.

## `sources/llvm-project/llvm/test/MC/ELF/debug-line.s`
Confirms `.loc` directives populate `.debug_line`, including non-instruction data (`.byte`, `.quad`) between locations. It is a low-level byte-for-byte line-table regression rather than a semantic DWARF dump test.

## `sources/llvm-project/llvm/test/MC/ELF/debug-line2.s`
Checks that two consecutive `.loc` directives produce two distinct line table states before a single `nop`. This protects the assembler from coalescing logically separate line updates.

## `sources/llvm-project/llvm/test/MC/ELF/debug-loc-label.s`
Validates `.loc_label` by checking line-table opcodes, symbol table offsets into `.debug_line`, and diagnostics for missing/duplicate labels. This file spans parser rules, debug-line sequence splitting, and symbol materialization into a non-code section.

## `sources/llvm-project/llvm/test/MC/ELF/debug-loc.s`
Regression test for line-table size when line numbers move backward (`2`, `4`, `3`), avoiding huge malformed `DW_LNS_advance_line` encodings. It is primarily about compact and correct signed line-delta handling.

## `sources/llvm-project/llvm/test/MC/ELF/debug-main-file.s`
Tests `-main-file-name` rewriting of DWARF compile-unit name and declaration file paths for base and subdirectory inputs. It is command-line debug metadata configuration coverage.

## `sources/llvm-project/llvm/test/MC/ELF/debug-md5-err.s`
Negative/diagnostic coverage for `.file ... md5 ...` syntax: missing keyword, bad tokenization, missing file number, and checksum consistency warning. It documents that checksum usage is syntax- and table-consistency-sensitive.

## `sources/llvm-project/llvm/test/MC/ELF/debug-md5.s`
Positive DWARF v5 test for `.file` MD5 checksums, checking directory table entries, file name entries, and `.debug_line_str` interned strings. This is the compact baseline for checksum support without `source` payloads.

## `sources/llvm-project/llvm/test/MC/ELF/debug-prefix-map.s`
Extensive coverage for `-fdebug-prefix-map` across DWARF v4/v5, relative and absolute source paths, precedence between multiple mappings, and resulting `DW_AT_comp_dir`/`DW_AT_decl_file`. It is the main path-remapping integration test.

## `sources/llvm-project/llvm/test/MC/ELF/debug-source.s`
Positive DWARF v5 test for `.file ... source "..."`, including multiline source payloads and `.debug_line_str` deduplication. It pairs naturally with `debug-md5.s` and `debug-file-options.s`.

## `sources/llvm-project/llvm/test/MC/ELF/diff.s`
Checks that `zed+(bar-foo)` is folded to a relocation against `zed` with addend `1` when `bar` and `foo` are in the same section. It demonstrates legal same-section difference folding inside a larger relocatable expression.

## `sources/llvm-project/llvm/test/MC/ELF/diff2.s`
Negative counterpart to `diff.s`: if `foo` moves to `.data` and `bar` stays in `.text`, the same expression is no longer relocatable. This file shows the section-locality precondition explicitly.

## `sources/llvm-project/llvm/test/MC/ELF/discriminator.s`
Tests `.loc ... discriminator 1` by checking both the relocation in `.rel.debug_line` and the decoded line table showing discriminator `1`. Integration-wise it covers extended line-table state beyond plain line/column.

## `sources/llvm-project/llvm/test/MC/ELF/div-by-zero.s`
Ensures division/modulo by zero in expressions yields a normal “expected relocatable expression” error instead of crashing. It is defensive robustness coverage for expression evaluation.

## `sources/llvm-project/llvm/test/MC/ELF/dot-symbol-assignment.s`
Exercises assignments to the location counter `.` to create holes and absolute repositioning within `.text`, then validates final section bytes. This is useful study material for how LLVM models `. = expr` and zero-filling gaps.

## `sources/llvm-project/llvm/test/MC/ELF/dwarf-file0.s`
Shows that `.file 0` is a DWARF v5 feature and upgrades older requested versions to v5 behavior; the re-emitted assembly preserves `.file 0` while suppressing redundant copies. It is a version-policy test for file-table numbering semantics.

## `sources/llvm-project/llvm/test/MC/ELF/dwarf-loc0.s`
Checks that `.loc 0 ...` is legal only in DWARF v5 when file 0 exists, and errors for earlier versions. This is a small but important version-gated line-table rule.

## `sources/llvm-project/llvm/test/MC/ELF/dwarf64-err.s`
Negative option coverage: DWARF64 is unsupported before DWARF v3 and unsupported on 32-bit targets. It protects command-line validation around debug-format selection.

## `sources/llvm-project/llvm/test/MC/ELF/dwo-restrict-relocs.s`
Rejects relocations to/from `.dwo` sections under split DWARF. This enforces the invariant that dwo side objects contain only relocation-free debug payload.

## `sources/llvm-project/llvm/test/MC/ELF/dwo-sections.s`
Positive split-DWARF test: normal object keeps `.text`, while the sidecar DWO file holds `.foo.dwo` with resolved data. It shows how `-split-dwarf-file` partitions emitted sections.

## `sources/llvm-project/llvm/test/MC/ELF/elf_directive_previous.s`
Tests `.previous` section-stack behavior by toggling between `.bss` and `.text`. This is parser/state-machine coverage for GNU section navigation directives.

## `sources/llvm-project/llvm/test/MC/ELF/elf_directive_section.s`
Simple directive round-trip test for `.bss`, `.rodata`, `.tbss`, and `.tdata`. It verifies the assembler recognizes and emits canonical ELF section names.

## `sources/llvm-project/llvm/test/MC/ELF/empty-dwarf-lines.s`
Ensures that a file directive with no `.loc` records still creates a minimal `.debug_line` section of fixed small size. Integration role: debug-line scaffolding exists independently of actual line programs.

## `sources/llvm-project/llvm/test/MC/ELF/empty.s`
Verifies empty ELF object creation for Linux, Darwin-triple-as-ELF, and Windows-triple-as-ELF, including default `.text`, `.symtab`, and `.strtab`. It is a foundational smoke test for object container initialization.

## `sources/llvm-project/llvm/test/MC/ELF/entsize.s`
Checks `sh_entsize` for mergeable string and constant sections created via `.section ...,"aMS"/"aM"`. This is important for ABI-correct merge semantics and string pooling.

## `sources/llvm-project/llvm/test/MC/ELF/exclude-debug-dwo.s`
Confirms `.debug_*.dwo` sections get `SHF_EXCLUDE`, with `.debug_str.dwo` also keeping merge/string flags. It validates default section-flag policy for split-DWARF payload sections.

## `sources/llvm-project/llvm/test/MC/ELF/expand-var.s`
Tests symbol-variable expansion and weak aliasing inside relocation expressions, showing a weak alias `d` still drives a relocation while arithmetic-only aliases like `d2` resolve absolutely. It is a focused look at symbol assignment propagation.

## `sources/llvm-project/llvm/test/MC/ELF/file.s`
Checks STT_FILE symbol creation and coexistence with ordinary symbols of the same name, plus ordering of subsequent locals after each `.file`. This is symbol-table behavior rather than DWARF behavior.

## `sources/llvm-project/llvm/test/MC/ELF/gen-dwarf.s`
End-to-end generation test for debug sections/relocations across DWARF versions, plus assembly output differences for CU headers and abbrev references. It is a central reference for baseline DWARF section wiring on ELF.

## `sources/llvm-project/llvm/test/MC/ELF/gen-dwarf64.s`
Tests full DWARF64 emission on x86-64 for versions 3 and 5: 64-bit relocations among debug sections, DWARF64 CUs/line tables/range lists, and the fact that `.eh_frame` remains DWARF32. It is the key study file for LLVM’s mixed DWARF64 + EH32 behavior.

## `sources/llvm-project/llvm/test/MC/ELF/global-offset.s`
Checks special-case encoding of `_GLOBAL_OFFSET_TABLE_` references on i386, especially accounting for the instruction-prefix bytes in addends. This is a subtle relocation/addend correctness test for GOTPC style references.

## `sources/llvm-project/llvm/test/MC/ELF/gnu-type-diagnostics.s`
Negative parser coverage for `.type` spellings and bad section type syntax. It documents accepted GNU forms by showing rejected ones.

## `sources/llvm-project/llvm/test/MC/ELF/gnu-type.s`
Positive round-trip coverage for many `.type` spellings: `STT_FUNC`, `@function`, `%function`, quoted forms, and comma/no-comma syntax. It is a parser normalization test.

## `sources/llvm-project/llvm/test/MC/ELF/gnu-unique.s`
Validates `@gnu_unique_object`: OSABI flips to GNU, symbol binding becomes `UNIQUE`, and relocations reference the symbol rather than the section. This is important ELF ABI behavior for unique globals.

## `sources/llvm-project/llvm/test/MC/ELF/got-relaxed-i386.s`
Tests x86 i386 GOT relocation relaxation: memory `mov` gets `R_386_GOT32X` by default, while disabling relaxation falls back to `R_386_GOT32`. It isolates the target backend’s relaxable relocation selection.

## `sources/llvm-project/llvm/test/MC/ELF/got-relaxed-no-relax.s`
Checks cases that must not use relaxable GOT relocations on x86-64: `@GOT`, `@GOTPCREL(%rip)`, and literal `.long foo@GOTPCREL`. This protects against over-aggressive relocation relaxation.

## `sources/llvm-project/llvm/test/MC/ELF/got.s`
Ensures x86-64 emits `R_X86_64_GOT32` and relaxable `R_X86_64_GOTPCRELX`, and does not invent `_GLOBAL_OFFSET_TABLE_` as a side effect. It is a concise GOT relocation baseline.

## `sources/llvm-project/llvm/test/MC/ELF/group.s`
Broad COMDAT/group test: multiple `.group` sections, local/global signatures, inclusion of relocation sections, and `llvm-readelf -g` display. It is the main integration reference for ELF section groups in this subset.

## `sources/llvm-project/llvm/test/MC/ELF/ident.s`
Checks `.ident` strings are concatenated into `.comment` with mergeable string section flags. It documents the exact ELF representation of assembler-ident metadata.

## `sources/llvm-project/llvm/test/MC/ELF/ifunc-alias.s`
Tests that aliases of a GNU indirect function retain `IFUNC` type through chained `.set`, unless explicitly retyped to something else like `@tls_object`. This is symbol-type propagation logic.

## `sources/llvm-project/llvm/test/MC/ELF/ifunc-gnu.s`
Checks that defining an `@gnu_indirect_function` changes OSABI from `NONE` to `GNU` on Linux but preserves a non-GNU OSABI like FreeBSD. It ties ifunc semantics to ELF header policy.

## `sources/llvm-project/llvm/test/MC/ELF/ifunc-reloc.s`
Verifies relocations against global and local IFUNC symbols stay symbol-based rather than being collapsed to section symbols, enabling later dynamic-linker `IRELATIVE` style behavior. This is a subtle relocation-target selection test.

## `sources/llvm-project/llvm/test/MC/ELF/layout-interdependency.s`
Stress test for mutually dependent `.fill` expressions whose validity depends on converged layout; adding an optional gap should flip one expression negative and error. It is about iterative layout convergence and correct failure once expressions settle.

## `sources/llvm-project/llvm/test/MC/ELF/layout-interdependency2.s`
A much larger convergence regression derived from Linux kernel patterns, using `.zero` sizes based on labels in multiple sections and discard metadata. The study value is in showing LLVM’s layout engine can iterate to a stable solution without “invalid number of bytes” failures.

## `sources/llvm-project/llvm/test/MC/ELF/layout-interdependency3.s`
Similar convergence coverage using `.space` instead of `.zero`, with two interdependent sections `.p` and `.q`. It checks both final instruction placement and the absence of prior negative-size failures.

## `sources/llvm-project/llvm/test/MC/ELF/lcomm.s`
Checks `.lcomm` creates local `.bss` objects with correct size and sequential offsets, including a very large 32 MiB object. It is the local-storage analogue of the `.comm` tests.

## `sources/llvm-project/llvm/test/MC/ELF/leb128-err.s`
Negative tests for `.uleb128`/`.sleb128` requiring absolute expressions: undefined symbols, cross-section differences, and later-defined symbols in different sections must all fail. It clarifies where expression resolution is too relocatable for LEB encoding.

## `sources/llvm-project/llvm/test/MC/ELF/leb128.s`
Positive counterpart showing same-section differences can be emitted as signed/unsigned LEB128, with exact bytes checked. It is a clean reference for assembled LEB output from label arithmetic.

## `sources/llvm-project/llvm/test/MC/ELF/lit.local.cfg`
Minimal lit configuration marking the directory unsupported unless the `X86` target exists. Its integration role is test gating rather than assembler semantics.

## `sources/llvm-project/llvm/test/MC/ELF/local-reloc.s`
Checks that relocations against local symbols are represented using the containing section symbol rather than the local symbol itself. This matches one of LLVM’s relocation-normalization policies and differs from some gas behaviors.

## `sources/llvm-project/llvm/test/MC/ELF/lto-discard.s`
Tests `.lto_discard` suppresses symbol definition/attribute effects for named symbols and only accepts identifiers. It is LLVM-specific metadata/control behavior likely used by LTO pipelines.

## `sources/llvm-project/llvm/test/MC/ELF/lto-set-conditional.s`
Exercises `.lto_set_conditional`, where symbols are emitted only if their controlling symbol materializes; pending conditionals flush when `a` appears, later ones emit immediately, nonexistent controllers keep symbols absent. This is another LLVM-specific symbol-table control feature.

## `sources/llvm-project/llvm/test/MC/ELF/many-instructions.s`
Assertion-enabled stress test for internal MC fragment sizing with many `movabsq $foo, %rax` instructions, checking `-debug-only=mc-dump` stats. It is about backend data-structure sizing and fragment splitting, not ELF layout visible to normal users.

## `sources/llvm-project/llvm/test/MC/ELF/many-sections-2.s`
Creates enough sections to require `.symtab_shndx`, then checks extended section indices for symbols in section number `0xFF00`. This is important ELF metadata scalability coverage.

## `sources/llvm-project/llvm/test/MC/ELF/many-sections-3.s`
Another large-section-count test, this time ensuring a high section index that numerically resembles `SHN_COMMON` is still interpreted as an ordinary section. It cross-checks both `llvm-readobj` and `llvm-nm`.

## `sources/llvm-project/llvm/test/MC/ELF/many-sections.s`
Near-threshold counterpart to `many-sections-2.s`: one section short of requiring `.symtab_shndx`, so none should be created. It documents the exact transition point at `SHN_LORESERVE`.

## `sources/llvm-project/llvm/test/MC/ELF/mc-dump.s`
Deep assertion/debug-output test for MC fragment dumps before and after layout, including align, org, relaxable branches, fixups, data fragments, and `.eh_frame` fragments when `-g` is enabled. It is primarily for developers studying internal fragment modeling rather than object semantics.

## `sources/llvm-project/llvm/test/MC/ELF/merge.s`
Checks relocation choice for symbols in mergeable sections: zero-offset references may collapse to section symbols, non-zero offsets should keep symbol-based relocations where needed. It is a nuanced test of relocation canonicalization in `SHF_MERGE` sections.

## `sources/llvm-project/llvm/test/MC/ELF/n_bytes.s`
Simple encoding test for `.2byte`, `.4byte`, `.8byte`, and `.int` with multiple operands, checking final `.text` contents and size. It serves as a baseline for literal-width directives.

## `sources/llvm-project/llvm/test/MC/ELF/no-fixup.s`
Confirms no relocation/fixup is emitted for `b-a` when both labels reside in the same fragment. This is a minimal proof of constant folding within a fragment.

## `sources/llvm-project/llvm/test/MC/ELF/no-reloc.s`
Ensures section-local algebra and aliasing across sections can still resolve to absolute zero/constant values without generating relocations. It is essentially a “resolver should finish the job” regression file.

## `sources/llvm-project/llvm/test/MC/ELF/nobits-non-zero-value.s`
Validates BSS/NOBITS restrictions: real bytes, fixups, non-zero fill, and non-zero `.org` in nobits sections are errors or warnings, while zero-fill variants remain legal. This is important ABI correctness coverage for sections that must not occupy file bytes.

## `sources/llvm-project/llvm/test/MC/ELF/noexecstack.s`
Checks `-no-exec-stack` adds `.note.GNU-stack` on ELF/Linux, while default Linux and Solaris behavior differ. This is ELF note-generation policy, not codegen.

## `sources/llvm-project/llvm/test/MC/ELF/norelocation.s`
Minimal sanity test that a call to a same-section defined label `bar` needs no relocation. It is the simplest branch-resolution case.

## `sources/llvm-project/llvm/test/MC/ELF/offset.s`
Tests symbol assignment to offsets within another symbol’s section, including value, section, and `st_size` inheritance across aliases and `.symver`. It is one of the best files here for understanding how LLVM propagates symbol metadata through `.set`/equates.

## `sources/llvm-project/llvm/test/MC/ELF/org.s`
Validates `.org` growth in both `.text` and `.bss`, including that `.org` in a `SHT_NOBITS` section is treated as zero initialization. It is a direct layout test for absolute location advancement.

## `sources/llvm-project/llvm/test/MC/ELF/osabi.s`
Checks ELF header OSABI selection for Linux/SystemV, Solaris, FreeBSD, and OpenBSD triples. The file is short but important because OSABI choices affect downstream tool interpretation.

## `sources/llvm-project/llvm/test/MC/ELF/pic-diff.s`
Tests PIC-style difference expression `baz - foo` where `foo` is in `.data`; relocation should target undefined `baz` with addend reflecting `foo`’s aligned offset. It is a subtle same-section/addend folding case.

## `sources/llvm-project/llvm/test/MC/ELF/plt.s`
Minimal check that `foo@PLT` produces `R_X86_64_PLT32`. It is the smallest direct PLT relocation baseline.

## `sources/llvm-project/llvm/test/MC/ELF/popsection.s`
Regression test that empty `.pushsection`/`.popsection` creates an empty section instead of crashing. It is section-stack robustness coverage.

## `sources/llvm-project/llvm/test/MC/ELF/pr19430.s`
Checks `.cfi_startproc` can begin without a preceding global symbol; the resulting `.rela.eh_frame` relocation should point into `.text` at offset `0x3E8`. This is a bug regression around anonymous procedure starts.

## `sources/llvm-project/llvm/test/MC/ELF/pr19582.s`
Regression for symbol assignment across sections: `c = b` in another section should still allow `.long a - c` to produce a proper PC-relative relocation. It is mostly about symbol-equate correctness under section switching.

## `sources/llvm-project/llvm/test/MC/ELF/pr9292.s`
Ensures unused `.globl foo` and referenced undefined `bar` both remain undefined global symbols. It is basic symbol-table preservation for undeclared/extern-like globals.

## `sources/llvm-project/llvm/test/MC/ELF/prefalign-convergence.s`
Assertion-enabled test for many `.prefalign` fragments proving convergence in two layout passes and showing expected NOP placement. It is primarily about the new/experimental prefalign fragment algorithm’s stability.

## `sources/llvm-project/llvm/test/MC/ELF/prefalign-errors.s`
Negative coverage for `.prefalign`: invalid alignment range, syntax errors, bad fill expressions, non-zero fill in `.bss`, and end symbols not in the current section. It documents the directive’s contract very explicitly.

## `sources/llvm-project/llvm/test/MC/ELF/prefalign-internal-align.s`
Checks that a `.p2align` inside a `.prefalign` body does not cause oscillating layouts and converges in three passes. It is another algorithmic-stability regression, now with debug locations and multiple sections.

## `sources/llvm-project/llvm/test/MC/ELF/prefalign.s`
Main behavioral test for `.prefalign`: interaction with section `sh_addralign`, multiple directives on one end symbol, NOP vs byte fill, multiple functions per section, body-size clamping, and BSS zero-fill legality. This is the definitive study file for the directive.

## `sources/llvm-project/llvm/test/MC/ELF/relax-all-flag.s`
Shows `-mc-relax-all` forces a short self-jump to relax to near form (`e9`) even when short form (`eb`) would suffice. It isolates the command-line relaxation policy from normal branch-distance logic.

## `sources/llvm-project/llvm/test/MC/ELF/relax-arith.s`
Large x86-64 test for relaxing arithmetic/immediate instructions to 16/32-bit immediate forms when symbol immediates require wider encodings. It covers `imul`, logical ops, adds/subs, compares, `push`, `adc`, and `sbb`, making it a broad backend relaxation reference.

## `sources/llvm-project/llvm/test/MC/ELF/relax-arith2.s`
Complementary x86-64 test ensuring small immediates use 8-bit encodings instead of wider relaxed forms. It defines the threshold behavior for many of the same opcodes as `relax-arith.s`.

## `sources/llvm-project/llvm/test/MC/ELF/relax-arith3.s`
Checks the same wide-immediate relaxation behavior as `relax-arith.s`, but for RIP-relative memory operands. It confirms operand addressing mode does not break immediate-width selection.

## `sources/llvm-project/llvm/test/MC/ELF/relax-arith4.s`
32-bit/i686 version for `push $imm` relaxation, distinguishing 8-bit and 32-bit immediate encodings. It ensures 32-bit target parity with the x86-64 push cases.

## `sources/llvm-project/llvm/test/MC/ELF/relax-branch-align.s`
Regression where branch relaxation growth interacts with `.p2align`; after fresh-offset recomputation the backward jump should remain short. It is a precise test of fused relaxation + alignment recomputation.

## `sources/llvm-project/llvm/test/MC/ELF/relax-branch.s`
Large real-world-style branch relaxation stress test requiring multiple passes and preserving short jumps where still valid. It is one of the main convergence/regression tests for x86 branch relaxation.

## `sources/llvm-project/llvm/test/MC/ELF/relax-crash.s`
No-crash regression involving `.debug_line`, section switching, and `.loc` creating a `MCDwarfLineAddrFragment`. The purpose is robustness, not a particular encoded output.

## `sources/llvm-project/llvm/test/MC/ELF/relax-recompute-align.s`
Tests that when a jump relaxes and shifts later code, intervening `.align` padding is recomputed so another branch can still use a short encoding. It captures a subtle multi-pass optimization/correctness dependency.

## `sources/llvm-project/llvm/test/MC/ELF/reloc-directive.s`
End-to-end test for `.reloc`: assembly syntax, constant-vs-section-relative offsets, relocation emission in multiple sections, and error cases for bad offsets/expressions. It is the primary reference for manual relocation injection semantics.

## `sources/llvm-project/llvm/test/MC/ELF/reloc-same-name-section.s`
Checks that relocations can distinguish between two separate sections both named `.foo`, one COMDAT and one ordinary. This matters because relocation symbol resolution must use section identity, not just name.

## `sources/llvm-project/llvm/test/MC/ELF/reloc-section-sym.s`
Validates `--reloc-section-sym` modes `all`, `internal`, and `none`, plus `--save-temp-labels`, affecting whether relocations reference section symbols or local symbols. It is the main policy test for relocation target canonicalization.

## `sources/llvm-project/llvm/test/MC/ELF/relocation-386.s`
Very broad 32-bit relocation test covering GOT/GOTOFF/GOTPC, TLS variants, PLT, PC-relative byte/word/long relocations, ELF IAMCU output, and several unsupported cases. It is the central i386 relocation matrix for this directory.

## `sources/llvm-project/llvm/test/MC/ELF/relocation-alias.s`
Tests relocation retargeting through symbol aliases: undefined aliases should redirect relocations to the real undefined symbol, defined global aliases remain symbol-based, and local aliases may still collapse to section relocations. This is subtle symbol-redirect logic with real downstream ABI consequences.

## `sources/llvm-project/llvm/test/MC/ELF/relocation-pc.s`
Checks raw PC-relative relocations for `loope 0`, `jmp -256`, and `.word 0x42 - .`, with exact negative addends. It is a compact reference for `R_X86_64_PC8/16/32`.

## `sources/llvm-project/llvm/test/MC/ELF/relocation.s`
Major x86-64 relocation coverage file: absolute, signed, PC-relative, GOTPC, GOTPCREL, PLT, COMDAT-local differences, `@gotpcrel`, `@plt`, `.code16`, weak symbols, and unsupported `@gotoff` diagnostics. This is one of the most important general relocation integration tests in the subset.

## `sources/llvm-project/llvm/test/MC/ELF/rename.s`
Regression for `.symver` renaming: relocation-canonicalization decisions must be made on the original symbol, then renamed only if symbol-based relocation is selected. It protects against using versioned names too early in relocation analysis.

## `sources/llvm-project/llvm/test/MC/ELF/section-combine.s`
Tests when repeated `.section` directives with `o`, `G`, `unique`, and linked-to-symbol parameters are considered the same or different section. The key study point is the effective identity tuple: name, group, unique ID, and linked-to symbol.

## `sources/llvm-project/llvm/test/MC/ELF/section-entsize-changed.s`
Negative test that reopening `.foo` with a different merge entry size errors, for both `.section` and `.pushsection`. It enforces section identity consistency across directives.

## `sources/llvm-project/llvm/test/MC/ELF/section-flags-changed.s`
Similar to the previous file, but for section flags: changing `.foo` from `"ax"` to `"awx"` or `""` is rejected. It protects assembler section table consistency.

## `sources/llvm-project/llvm/test/MC/ELF/section-flags-unknown.s`
Rejects processor-specific section flags on unrelated targets, while implicitly documenting that flags like `y` and `l` are target-specific. It is parser validation tied to target feature tables.

## `sources/llvm-project/llvm/test/MC/ELF/section-gnu.s`
Tests GNU/Solaris retain-style section flags: `"R"` maps to `SHF_GNU_RETAIN` on GNU-ish OSABIs and `SHF_SUNW_NODISCARD` on Solaris, with correct ELF header OSABI. This couples section-flag semantics to target OS policy.

## `sources/llvm-project/llvm/test/MC/ELF/section-linkorder-error.s`
Negative coverage for link-order sections `"ao"`: missing linked-to symbol, numeric linked-to token, and symbols not associated with a section are all rejected. It defines the validation rules for `SHF_LINK_ORDER`.

## `sources/llvm-project/llvm/test/MC/ELF/section-linkorder.s`
Positive minimal test for a link-order section using symbol `0`, confirming section flags and readelf output. It is the small happy-path counterpart to the previous error file.

## `sources/llvm-project/llvm/test/MC/ELF/section-numeric-flag.s`
Checks numeric section flag syntax (`"0x806"`, `"0x21"`) and resulting decoded flag sets. This documents that raw numeric flags are accepted and merged with normal section semantics.

## `sources/llvm-project/llvm/test/MC/ELF/section-numeric-invalid-type.s`
Verifies unknown numeric section types are preserved literally in objects and round-tripped in assembly. It is mostly about permissive parsing of vendor/private section types.

## `sources/llvm-project/llvm/test/MC/ELF/section-numeric-type.s`
Positive test for numeric type values mapping to known names (`0x70000001` -> `@unwind`). It shows both object interpretation and assembly pretty-print normalization.


