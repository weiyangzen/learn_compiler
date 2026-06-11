## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/longname-truncation.yaml`
- Purpose: synthetic PDB type input stressing very long `LF_STRUCTURE` names and unique names, likely for truncation/serialization limits in TPI handling.
- Important symbols/config: first record sets `Options: [None, HasUniqueName]` with enormous `Name` and `UniqueName`; second record is another long-name `LF_STRUCTURE` without `HasUniqueName`, with `UniqueName: ''` and `Size: 8`.
- Dependencies/integration: CodeView TPI schema consumed by LLVM PDB/yaml2pdb-style tests; exercises record encoding rather than language semantics.
- Risks/study notes: boundary behavior depends on name-length caps and distinct handling of display name vs unique name; empty `UniqueName` on a record without `HasUniqueName` is intentional and worth comparing against the flagged case.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-1.yaml`
- Purpose: first half of an IPI merge fixture for string/id deduplication.
- Important symbols/config: `LF_STRING_ID` records for `One`, `Two`, `OnlyInFirst`, `SubOne`, `SubTwo`; `LF_SUBSTR_LIST` combines `SubOne`/`SubTwo`; final `LF_STRING_ID` `Main` references the substring list via `Id: 4101`.
- Dependencies/integration: pure `IpiStream` input, so behavior under test is ID graph merging, not TPI merging.
- Risks/study notes: ordering is topological and index-sensitive; `Main` depends on canonicalization of both child string IDs and the `LF_SUBSTR_LIST`.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-2.yaml`
- Purpose: second half of the IPI merge fixture, reordering shared IDs and adding `OnlyInSecond`.
- Important symbols/config: shared atoms `SubTwo`, `SubOne`, `One`; unique atom `OnlyInSecond`; `LF_SUBSTR_LIST` uses reversed local indices `[4098, 4096]`; `Main` references that list via `Id: 4099`.
- Dependencies/integration: paired with `merge-ids-1.yaml` to verify order-independent merge of semantically identical ID graphs.
- Risks/study notes: the reversed emission order is the key stressor; a naïve merge keyed only by raw type index would fail.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-and-types-1.yaml`
- Purpose: mixed TPI/IPI merge fixture where ID records reference real type records across all major reference forms.
- Important symbols/config: TPI defines `LF_POINTER`, `LF_FIELDLIST`, `LF_ARGLIST`, `LF_STRUCTURE FooBar`, `LF_MFUNCTION`, and `LF_PROCEDURE`; IPI defines `LF_FUNC_ID main`, `LF_MFUNC_ID FooMethod`, and `LF_UDT_MOD_SRC_LINE` pointing at `FooBar`.
- Dependencies/integration: exercises cross-stream remapping from IPI IDs into merged TPI indices.
- Risks/study notes: comments state the three IPI record kinds that reference TPI (`LF_FUNC_ID`, `LF_UDT_MOD_SRC_LINE`, `LF_MFUNC_ID`); unintuitive but valid topological order is deliberate.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-and-types-2.yaml`
- Purpose: companion fixture varying record order and semantic equality to test which TPI/IPI entities should or should not merge.
- Important symbols/config: shared-shape `FooBar`; shared `int (int, char**)` procedure; distinct `void (int, char**)` procedure for `foo`; distinct member ID `FooMethod2` despite matching member-function type shape; `main`, `main2`, and `foo` emitted in a different IPI order.
- Dependencies/integration: relies on the merge algorithm deduplicating equivalent type graphs while keeping name-distinct ID records separate.
- Risks/study notes: comments define expected sharing precisely; member-function type equality is intentionally decoupled from member-function ID equality.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-types-1.yaml`
- Purpose: first half of a TPI-only merge test for recursive pointer chains, arg lists, procedures, and unique forward references.
- Important symbols/config: pointer ladder `uint32_t*`, `uint32_t**`, `uint32_t***`; `int64_t*` then pointer-to-pointer via `ReferentType: 4097`; forward-ref `struct OnlyInMerge1` with `HasUniqueName`; `LF_ARGLIST` and `LF_PROCEDURE` over the `uint32_t` chain.
- Dependencies/integration: consumed with `merge-types-2.yaml` to validate canonical type merging across reordered indices.
- Risks/study notes: procedure declares `ParameterCount: 0` while its arglist has three entries, so the fixture may intentionally probe tolerance to inconsistent metadata.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-types-2.yaml`
- Purpose: second TPI merge input with reordered but equivalent `uint32_t` chain, plus unique `int64_t**` and unique forward decl.
- Important symbols/config: reordered `uint32_t*`/`**`/`***`, shared-shape arglist and procedure, separate `int64_t*` and `int64_t**`, forward-ref `OnlyInMerge2`.
- Dependencies/integration: paired with `merge-types-1.yaml` for order-insensitive structural deduplication.
- Risks/study notes: presence of `OnlyInMerge2` ensures nonshared unique names survive merge; same `ParameterCount: 0` vs populated arglist appears here too.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/obj-hashes-1.yaml`
- Purpose: COFF object fixture for debug type hash stability from a `.debug$T` section.
- Important symbols/config: section `.debug$T` contains pointer/procedure type graph; static section symbol has `SectionDefinition.CheckSum: 2189213922`, `Length: 68`, `Number: 6`.
- Dependencies/integration: ABI-relevant because section checksum and type content influence object-level hash/merge behavior in PDB pipelines.
- Risks/study notes: emitted type order differs from the paired file, so tests likely check hash equivalence despite local index changes.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/obj-hashes-2.yaml`
- Purpose: second COFF object hash fixture with extra type noise and reordered `.debug$T` records.
- Important symbols/config: adds `double**`, reorders `int**`, `int***`, `char**`; still uses the same static section symbol checksum and length as file 1.
- Dependencies/integration: paired with `obj-hashes-1.yaml` to verify hashing/canonicalization ignores inconsequential record order differences.
- Risks/study notes: identical section checksum despite different visible type ordering suggests the test is about downstream computed hashes, not raw file-diff equivalence.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/objfilename.yaml`
- Purpose: minimal DBI fixture for object filename propagation into a PDB.
- Important symbols/config: single module with `Module` and `ObjFile` both set to `C:\src\test.obj`.
- Dependencies/integration: drives DBI module metadata rather than symbol/type streams.
- Risks/study notes: Windows path formatting is part of the payload; tests may be sensitive to path normalization or escaping.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/one-symbol.yaml`
- Purpose: minimal module symbol-stream fixture containing one known symbol record.
- Important symbols/config: module `one-symbol.yaml` has one `S_OBJNAME` record with `ObjectName: 'c:\foo\one-symbol.yaml'`.
- Dependencies/integration: exercises DBI `Modi` record decoding and object-name display logic.
- Risks/study notes: useful as a baseline for symbol parsing; lowercase drive/path may be intentional for case-preservation checks.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/source-names-1.yaml`
- Purpose: DBI fixture for module source-file name extraction.
- Important symbols/config: module/object both `C:\src\test.obj`; `SourceFiles` contains `C:\src\test.c`.
- Dependencies/integration: likely paired diff against `source-names-2.yaml`.
- Risks/study notes: single-source-file case isolates filename reporting from multi-file ordering issues.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/source-names-2.yaml`
- Purpose: alternate DBI source-name fixture differing only by source extension.
- Important symbols/config: same module/object path as file 1, but `SourceFiles` contains `C:\src\test.cc`.
- Dependencies/integration: tests that source file enumeration reflects the embedded list, not inferred object basename.
- Risks/study notes: `.c` vs `.cc` makes this a good regression pair for caching or dedup keyed too coarsely.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/symbolformat-fpo.cpp`
- Purpose: tiny source used to generate a PDB-bearing object with frame-pointer omission (`/Oy`) and optimization (`/Ox`).
- Important symbols/config: one function `unsigned fpo_func(unsigned n) { return n * 2; }`; compile comment is part of the test contract.
- Dependencies/integration: linked with `symbolformat.cpp` to populate symbol-format tests with an FPO function.
- Risks/study notes: behavior depends more on compile flags than source complexity; the function body is intentionally trivial.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/symbolformat.cpp`
- Purpose: rich C++ source designed to emit diverse PDB symbol/type records.
- Important symbols/config: abstract/virtual `A`, virtual inheritance via `B`, nested enum/typedef members in `MemberTest`, many scalar/pointer/array globals, pointer-to-member references in `main`, and `_purecall` stub to satisfy linkage.
- Dependencies/integration: compile and link instructions in comments define the artifact shape; paired with `symbolformat-fpo.cpp`.
- Risks/study notes: the file is about forcing debug-info coverage, not runtime behavior; locals in `main` intentionally reference enums, typedefs, member functions, globals, and inheritance metadata so the linker cannot discard related symbols.

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/unknown-symbol.yaml`
- Purpose: DBI symbol-stream fixture for unknown or reserved symbol kind handling.
- Important symbols/config: one `S_RESERVED1` record encoded as `UnknownSym` with raw `Data: 123456789ABCDEF0`.
- Dependencies/integration: exercises fallback decoding/printing for unsupported symbol kinds.
- Risks/study notes: raw payload preservation matters; tests likely ensure tools do not crash or misparse reserved record kinds.

## `sources/llvm-project/llvm/test/DebugInfo/PowerPC/lit.local.cfg`
- Purpose: target gate for PowerPC-specific debug-info tests.
- Important symbols/config: `config.unsupported = True` unless `"PowerPC"` is present in `config.root.targets`.
- Dependencies/integration: lit configuration file; controls test discovery/skip behavior.
- Risks/study notes: simple substring membership means target naming conventions matter.

## `sources/llvm-project/llvm/test/DebugInfo/RISCV/eh-frame.s`
- Purpose: assembly test checking generated `.eh_frame` CIE/FDE encoding for RV32 and RV64.
- Important symbols/config: `llvm-mc` on `riscv32` and `riscv64`, `.cfi_startproc`/`ret`/`.cfi_endproc`, `FileCheck` asserts version, augmentation `"zR"`, data alignment `-4` vs `-8`, return address column `1`, augmentation data `1B`, and FDE range.
- Dependencies/integration: depends on MC emitter, DWARF CFI lowering, and `llvm-dwarfdump -eh-frame`.
- Risks/study notes: comment calls out a known divergence from GNU `gas`; the test locks LLVM’s chosen alignment semantics and PC-relative FDE pointer encoding.

## `sources/llvm-project/llvm/test/DebugInfo/RISCV/lit.local.cfg`
- Purpose: target gate for RISC-V debug-info tests.
- Important symbols/config: disables the directory unless `"RISCV"` is in `config.root.targets`.
- Dependencies/integration: lit-only control file.
- Risks/study notes: same pattern as other architecture-local configs.

## `sources/llvm-project/llvm/test/DebugInfo/Sparc/lit.local.cfg`
- Purpose: target gate for Sparc debug-info tests.
- Important symbols/config: marks tests unsupported unless `"Sparc"` exists in configured targets.
- Dependencies/integration: lit configuration.
- Risks/study notes: purely infrastructural.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/aarch64-mapping-symbol.s`
- Purpose: symbolizer regression ensuring AArch64 mapping symbols `$d`/`$x` are ignored for address-to-symbol resolution.
- Important symbols/config: object is built with `llvm-mc -triple=aarch64`; `llvm-nm --special-syms` verifies mapping-symbol placement; `llvm-symbolizer` on addresses `0`, `4`, `0xc` must all resolve to `foo`.
- Dependencies/integration: depends on assembler-emitted mapping symbols and symbolizer symtab filtering.
- Risks/study notes: verifies both presence and suppression of mapping symbols; the `.word`/`nop` mix is there to force data/code/data mapping boundaries.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/arm-mapping-symbol.s`
- Purpose: ARM/Thumb variant of mapping-symbol filtering.
- Important symbols/config: builds twice, once for `armv7-none-linux` and once for `thumbv7-none-linux`; checks `$a`/`$d` for ARM and `$t`/`$d` for Thumb; symbolizer should return `foo` for mapped addresses.
- Dependencies/integration: assembler mode affects which mapping symbol prefix appears.
- Risks/study notes: dual-triple coverage matters because ARM and Thumb use different code mapping markers.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/csky-mapping-symbol.s`
- Purpose: CSKY mapping-symbol suppression test.
- Important symbols/config: `llvm-nm --special-syms` must show `$d` and `$t`; `llvm-symbolizer` at `0`, `4`, `0xc` should still return `foo`.
- Dependencies/integration: same symtab filtering path as other mapping-symbol tests, but for a different target backend.
- Risks/study notes: useful for checking that target-specific mapping prefixes are not hardcoded only for ARM/AArch64.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/data-command-symtab.yaml`
- Purpose: ELF/yaml2obj fixture verifying `llvm-symbolizer` `DATA` queries use generic symtab address lookup across symbol types.
- Important symbols/config: `.text` at `0x1000`, `.data` at `0x2000`; symbols `func` (`STT_FUNC`), `data` (`STT_OBJECT`), and `notype` (implicit `STT_NOTYPE`) with distinct ranges.
- Dependencies/integration: feeds `yaml2obj` then `llvm-symbolizer --obj=%t 'DATA ...'`.
- Risks/study notes: comment explicitly states function and data symbols are treated uniformly internally; the test guards that design.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/riscv-mapping-symbol.s`
- Purpose: RISC-V mapping-symbol filtering for symbolization.
- Important symbols/config: built for `riscv64`; addresses `0`, `4`, `0xc` must all symbolize to `foo`.
- Dependencies/integration: relies on backend-generated `$d`/`$x` symbols even though the file only checks symbolizer output, not `llvm-nm`.
- Risks/study notes: less introspective than the other mapping tests because it does not assert symbol-table contents directly.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/riscv-temporary-symbol.s`
- Purpose: ensure temporary assembler-generated `.L0` symbols from `.file`/`.loc`/CFI machinery are ignored by the symbolizer.
- Important symbols/config: `llvm-readelf -s` asserts a local empty-name `.L0` at address `4`; symbolizer queries `0` and `4` should still resolve to `foo`.
- Dependencies/integration: covers interaction between symbolizer and assembler-generated local NOTYPE symbols.
- Risks/study notes: the second query intentionally targets an address at or beyond the temporary symbol to prevent accidental selection of the empty-name local.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file-conflict.s`
- Purpose: regression for filename selection when symtab `STT_FILE` and `.debug_line` disagree.
- Important symbols/config: `.file "1.c"` then `.file 0 "/tmp" "0.c"`; symbolizer for `foo` should report `1.c:0:0`.
- Dependencies/integration: tests precedence rules in symtab-based filename recovery.
- Risks/study notes: comment explicitly calls the input bogus; test encodes LLVM’s chosen conflict-resolution policy: preceding `STT_FILE` wins.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file.s`
- Purpose: symtab-only filename attribution for local symbols using preceding `STT_FILE`.
- Important symbols/config: three `.file` directives before `local1`, `local2`, `local3`; symbolizer queries `0`, `1`, `2` should map each symbol to `1.c`, `2.c`, `3.c`.
- Dependencies/integration: validates local-symbol filename tracking without needing DWARF line info.
- Risks/study notes: demonstrates filename association is positional in the symtab stream.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file2.yaml`
- Purpose: multi-document ELF fixture covering missing `STT_FILE`, invalid `st_name`, and `DATA` lookup with misleading debug-section symbols.
- Important symbols/config: doc 1 shows local/global/weak symbols with incomplete `STT_FILE` context; doc 2 has `StName: 0xffff` on an `STT_FILE` and expects an error; doc 3 places a weak `debug` symbol in `.debug` at `0x1001` and `code` in `.text` at `0x1000`, and `DATA 0x1001` should resolve to `code`.
- Dependencies/integration: stresses `yaml2obj`, symtab parsing, error reporting, and symbolizer data-command filtering.
- Risks/study notes: comments document known limitations: no filename for non-local symbols in mixed-file cases, and invalid `STT_FILE` currently loses the symbol name too.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-ifunc.s`
- Purpose: test symbolization of GNU indirect function symbols.
- Important symbols/config: global `g_ifunc` and local `l_ifunc` are created with `.set` to resolver labels and `.type ... @gnu_indirect_function`.
- Dependencies/integration: exercises `.symtab` handling of `STT_GNU_IFUNC`.
- Risks/study notes: TODO notes missing filename recovery for the local ifunc from preceding `STT_FILE`.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-ignored.s`
- Purpose: ensure `.symtab` symbolization ignores `STT_SECTION` and `STT_TLS`.
- Important symbols/config: relocations reference section symbols `a` and `c`; TLS symbol `tls` lives in `.tbss`; symbolizer at address `0` should resolve to ordinary label `b` with filename `1.c`.
- Dependencies/integration: validates filtering logic over different ELF symbol classes.
- Risks/study notes: this guards against noisy section/TLS symbols shadowing real program labels.

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-notype.s`
- Purpose: regression for symbolizing common assembly `STT_NOTYPE` symbols, including sized and unsized locals.
- Important symbols/config: global `_start`, global `g_notype` with explicit `.size`, local `l_notype` with `.size`, and `l_notype_nosize` without size; checks both `--inlines` and `--no-inlines`.
- Dependencies/integration: exercises address-range selection in symtab symbolization.
- Risks/study notes: expected output includes one unresolved gap and a TODO for out-of-bounds handling on the last unsized symbol, so the file documents current behavior as much as intended behavior.

## `sources/llvm-project/llvm/test/DebugInfo/SystemZ/eh_frame.s`
- Purpose: SystemZ `.eh_frame` encoding test using a realistic prologue/epilogue with GPR/FPR saves.
- Important symbols/config: `check_largest_class` emits multiple `.cfi_offset` and `.cfi_def_cfa_offset`; `llvm-objdump -s` bytes are checked against a fixed CIE/FDE layout.
- Dependencies/integration: backend-specific CFI lowering for `s390x-linux-gnu`.
- Risks/study notes: comments include the expected readelf rendering, which is the semantic source of truth behind the raw byte checks.

## `sources/llvm-project/llvm/test/DebugInfo/SystemZ/eh_frame_personality.s`
- Purpose: SystemZ unwind test covering personality and LSDA augmentation encoding.
- Important symbols/config: `foo` uses `.cfi_personality 155, DW.ref.__gxx_personality_v0` and `.cfi_lsda 27, .Lexception0`; a COMDAT data object defines `DW.ref.__gxx_personality_v0`.
- Dependencies/integration: tests CIE augmentation string `"zPLR"` and FDE augmentation payload emission.
- Risks/study notes: byte-level checks are sensitive to relocation/augmentation encoding choices; this is ABI-facing unwind metadata.

## `sources/llvm-project/llvm/test/DebugInfo/SystemZ/lit.local.cfg`
- Purpose: target gate for SystemZ debug-info tests.
- Important symbols/config: disables the directory unless `"SystemZ"` is built.
- Dependencies/integration: lit configuration.
- Risks/study notes: none beyond target-name dependency.

## `sources/llvm-project/llvm/test/DebugInfo/SystemZ/variable-loc.s`
- Purpose: large hand-authored DWARF/SystemZ object checking relocation forms and variable location encoding.
- Important symbols/config: comments call out expected `R_390_32` use for `DW_FORM_strp` and `R_390_64` for `DW_FORM_addr`; full `.debug_info`, `.debug_abbrev`, `.debug_str`, `.debug_line`, and function `main` are emitted manually; local vars `main_arr` and `val` use block-form `DW_AT_location`.
- Dependencies/integration: exercises assembler, relocations, DWARF section layout, and `llvm-dwarfdump -v`.
- Risks/study notes: extremely brittle by design; any DWARF encoding or relocation policy change can break it. It is valuable as a reference specimen for old DWARF v2-style hand encoding.

## `sources/llvm-project/llvm/test/DebugInfo/WebAssembly/lit.local.cfg`
- Purpose: target gate for WebAssembly debug-info tests.
- Important symbols/config: unsupported unless `"WebAssembly"` appears in configured targets.
- Dependencies/integration: lit configuration.
- Risks/study notes: infrastructural only.

## `sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_dwarf64.s`
- Purpose: X86 DWARF64 regression ensuring `DW_OP_call_ref` is parsed and verified correctly in a DWARF64 CU.
- Important symbols/config: manual `.debug_abbrev` and `.debug_info`; DWARF64 marker `0xffffffff`, 64-bit unit length, DWARF v5 CU, variable with `DW_AT_location` exprloc containing opcode `154` (`DW_OP_call_ref`) and 64-bit operand `0x1100223344`.
- Dependencies/integration: consumed by `llvm-dwarfdump -debug-info` and `-verify`.
- Risks/study notes: verifies that the expression is accepted, not flagged as invalid; operand-size handling is the core concern.

## `sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_unexpected.s`
- Purpose: negative test ensuring `DW_OP_call_ref` is not interpreted in a location list entry.
- Important symbols/config: `.debug_loc` entry contains opcode `0x9a` plus a 32-bit operand; dummy `.debug_info` CU exists only to provide address size.
- Dependencies/integration: `llvm-dwarfdump -debug-loc` should print a decoding error for the bytes.
- Risks/study notes: useful boundary between DWARF expression contexts; same opcode is valid in exprloc but not here.

## `sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_ver2.s`
- Purpose: regression for operand-size parsing of `DW_OP_call_ref` when the CU version is 2.
- Important symbols/config: DWARF v2 CU, block-form location containing `DW_OP_call_ref` plus a 32-bit operand `0x11223344`; comment explains old code incorrectly tied operand size to address size for version 2.
- Dependencies/integration: `llvm-dwarfdump` should still show `DW_OP_call_ref 0x11223344`.
- Risks/study notes: the test intentionally uses an opcode introduced after DWARF2 to verify parser robustness rather than strict spec conformance.

## `sources/llvm-project/llvm/test/DebugInfo/X86/abbr_offset.s`
- Purpose: regression for nonzero abbreviation-section offsets, simulating `ld -r` output.
- Important symbols/config: two separate abbrev tables `.Labbrev1` and `.Labbrev2`; two compilation units in `.debug_info` point at different abbrev offsets; `FileCheck` expects `abbr_offset = 0x0000` and `0x0008`.
- Dependencies/integration: tests DWARF reader’s ability to honor per-CU abbrev offsets.
- Risks/study notes: compact but ABI-relevant; failures here would imply parsers incorrectly assuming `.debug_abbrev` always starts at offset zero.
