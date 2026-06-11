## `sources/elfutils/tests/run-readelf-dwz-multi.sh`
- Purpose: regression test for `readelf --debug-dump=info` against DWZ multi-file alternate debug info, including both a main executable/shared object pair and a string-heavy `.multi` case.
- Important mechanics: stages `testfile_multi.dwz` once beside the binary and once under `.dwz/`, then compares exact `readelf` output showing `GNU_strp_alt` and `GNU_ref_alt` resolution from alternate debug data. A second fixture checks alternate-string usage in `testfile-dwzstr`.
- Dependencies: `test-subr.sh`, `testfiles`, `testrun_compare`, `${abs_top_builddir}/src/readelf`; fixtures are prebuilt from the commented GCC/DWZ commands.
- Integration role: validates that elfutils locates DWZ companion files in both standard locations and correctly renders imported units, alternate references, and alt-string-backed attributes for executables and DSOs.
- Risks: highly brittle to fixture regeneration because expected output hardcodes section numbers, CU offsets, compiler producer strings, absolute source paths, and symbol addresses; it is only stable if the shipped binaries stay unchanged.
- Study notes: this is a good map of DWZ-specific DWARF forms actually exercised by `readelf`: `imported_unit`, `GNU_ref_alt`, `GNU_strp_alt`, and fallback lookup in `.dwz/`.

## `sources/elfutils/tests/run-readelf-fat-lto.sh`
- Purpose: verifies `readelf` decoding of DWARF5 `.debug_loclists` and `.debug_rnglists` inside a GCC `-ffat-lto-objects` object.
- Important mechanics: runs `readelf --debug-dump=loc --debug-dump=ranges -N -U` on `testfile-dwarf5-fat-lto.o`, so output stays raw and symbol/address decoration is suppressed.
- Dependencies: `test-subr.sh`, prebuilt `testfile-dwarf5-fat-lto.o`, `readelf`.
- Integration role: covers a niche producer format where LTO objects still carry normal object code plus DWARF5 list tables; ensures elfutils doesn’t mis-handle zero-based `start_length` entries and compact tables.
- Risks: narrow coverage; it checks one minimal table shape and one CU base only, so regressions in richer loclist/rnglist opcodes could still slip through.
- Study notes: the `-N -U` pairing is intentional here because the test cares about raw DWARF table decoding, not symbol lookup policy.

## `sources/elfutils/tests/run-readelf-frames.sh`
- Purpose: checks `readelf --debug-dump=frames` on an AArch64 binary with `.eh_frame_hdr` and `.eh_frame` content, including PAC/BTI-related unwind opcodes.
- Important mechanics: expected output includes the frame search table plus all CIE/FDE programs; notably exercises `AARCH64_negate_ra_state`, CFA adjustments, and restore sequences.
- Dependencies: `test-subr.sh`, `testfile-gnu-property-note-aarch64` fixture, `readelf`.
- Integration role: validates unwind decoding for AArch64-specific call frame instructions and the table/header view used by debuggers and exception unwinders.
- Risks: exact offsets, FDE counts, and address ranges are fixture-specific; failures may arise from any producer-side change in unwind layout, not only `readelf` bugs.
- Study notes: this script pairs naturally with `run-readelf-n.sh`, since both consume the same AArch64 test binary but inspect different ELF subsystems.

## `sources/elfutils/tests/run-readelf-gdb_index.sh`
- Purpose: regression coverage for `readelf --debug-dump=gdb_index` across `.gdb_index` format versions 5, 7, and 9, plus a Fortran-produced v9 case.
- Important mechanics: validates CU/TU lists, address maps, symbol hash table entries, v7 symbol-kind annotations, and v9 shortcut table decoding including a “missing main info” case.
- Dependencies: `test-subr.sh`, four prebuilt fixtures, `readelf`; comments document generation via GCC/GDB/GDB-add-index/GFortran.
- Integration role: ensures elfutils understands several historical GDB index layouts and language-specific shortcut metadata, not just one modern producer.
- Risks: symbol slot numbers, CU numbering, and language/name shortcut rendering are format-sensitive and easy to break if parser assumptions change; coverage is still fixture-driven rather than semantic.
- Study notes: useful contrast between v5/v7 and v9: v9 adds `shortcut offset`, 1-based CU references in output, and richer symbol-kind reporting.

## `sources/elfutils/tests/run-readelf-info-plus.sh`
- Purpose: smoke test for `readelf --debug-dump=info+` when a split DWARF skeleton points at the wrong `.dwo` payload.
- Important mechanics: copies `testfile-world5.dwo` to `testfile-hello5.dwo` and only checks that `testrun` succeeds, not a specific textual dump.
- Dependencies: `test-subr.sh`, `testfile-splitdwarf-5`, `testfile-world5.dwo`, temporary copied `testfile-hello5.dwo`, `readelf`.
- Integration role: guards against crashes or fatal lookup failures in the “wrong split-unit file found by name” path.
- Risks: because it does not assert output, it is a stability/non-crash test rather than a correctness test; subtle misrendering could pass.
- Study notes: `info+` is the feature under test, not plain `info`; the script specifically targets split-unit resolution logic.

## `sources/elfutils/tests/run-readelf-line.sh`
- Purpose: broad line-table regression suite for `readelf --debug-dump=line` and `--debug-dump=decodedline` over DWARF2, DWARF4, DWARF5, multiple CUs, and a PPC64 case with `Min instruction length > 1`.
- Important mechanics: checks raw opcode streams, decoded file/directory tables, discriminator handling, prologue-end markers, and the structural differences between DWARF4 and DWARF5 line table headers.
- Dependencies: `test-subr.sh`, several prebuilt binaries (`testfilefoobarbaz`, `testfile-ppc64-min-instr`, `testfile-dwarf-4`, `testfile-dwarf-5`), `readelf`.
- Integration role: covers both parser layers: low-level statement decoding and higher-level pretty-printing of line rows across versions and architectures.
- Risks: very brittle because it embeds exact offsets, CU ids, absolute source paths, and instruction addresses; any fixture rebuild with a different compiler can invalidate large blocks.
- Study notes: the long DWARF4 vs DWARF5 comparison is especially useful for understanding what changed in v5: directory/file tables become typed tables, while the executed line program stays effectively the same.

## `sources/elfutils/tests/run-readelf-lnames.sh`
- Purpose: tests DWARF5 language metadata rendering, especially `DW_AT_language_name` and `DW_AT_language_version`, on mixed C++20 and C23 compilation units.
- Important mechanics: expected output shows legacy `language` enum values (`C_plus_plus_14`, `C11`) alongside newer `language_name` and `language_version` attributes that reveal the true source standards.
- Dependencies: `test-subr.sh`, `testfile-lnames`, `readelf`; comments document generation with experimental GCC 15.
- Integration role: ensures `readelf` prints newer language-identification attributes rather than relying solely on coarse legacy enums.
- Risks: tightly coupled to one compiler’s current emission strategy; if GCC updates the legacy enum it chooses, the fixture text must change even if elfutils is correct.
- Study notes: this fixture exists precisely because standard version can no longer be inferred from `DW_AT_language` alone.

## `sources/elfutils/tests/run-readelf-loc.sh`
- Purpose: extensive coverage for `readelf --debug-dump=loc` over classic `.debug_loc`, DWARF5 `.debug_loclists`, split DWARF/DWO variants, GNU DebugFission, and a partial split/non-split mixed case.
- Important mechanics: exercises normal processed output, `-N` no-symbol resolution, `-U` raw output, DWARF4 `GNU_entry_value`, DWARF5 `entry_value`, `addrx`, `startx_length`, `offset_pair`, and list offset tables in `.dwo`.
- Dependencies: `test-subr.sh`, many prebuilt fixtures (`testfileloc`, `testfile-dwarf-4/5`, splitdwarf files, DWO files), `readelf`.
- Integration role: this is a core DWARF location-list regression suite; it validates both address interpretation and expression pretty-printing across on-disk formats.
- Risks: complex and fixture-heavy; failures may come from list header decoding, skeleton/DWO address-base linkage, or expression formatting, so triage can be noisy. Output is highly version/producer sensitive.
- Study notes: the script doubles as a format tutorial: compare the same semantic locations across DWARF4, DWARF5, and GNU split-dwarf encodings to see exactly what changed.

## `sources/elfutils/tests/run-readelf-macro.sh`
- Purpose: checks `readelf --debug-dump=macro` on both GCC-style DWARF4 macro info and Clang-style DWARF5 macro info.
- Important mechanics: first fixture validates include chains plus a large indirect builtin-macro table and user macros from `common.h`; second fixture validates DWARF5 `strx`-backed macro strings, inline user macros, and Clang’s very large predefined macro set.
- Dependencies: `test-subr.sh`, `testfilemacro`, `testfileclangmacro`, `readelf`.
- Integration role: ensures elfutils can parse both old and new macro sections, including include nesting, file stack transitions, indirect strings, and producer-specific builtin macro inventories.
- Risks: enormous expected outputs are inherently brittle and expensive to review; many lines are compiler-version fingerprints rather than elfutils-specific behavior.
- Study notes: the most important signal is structural: offset headers, `start_file`/`end_file`, include-offset references, and macro string form (`indirect` vs `strx`).

## `sources/elfutils/tests/run-readelf-macros.sh`
- Purpose: regression test for DWARF5 macro sections in an object file that contains multiple `.debug_macro` sections, including standard headers.
- Important mechanics: validates one section tied to the translation unit include stack, one large builtin-predefine section, plus separate sections for `stdc-predef.h` and `stdbool.h`.
- Dependencies: `test-subr.sh`, `testfile-macros-object.o`, `readelf`.
- Integration role: covers object-file macro-section traversal where macro data is split across multiple sections and referenced via include offsets, not just one monolithic table.
- Risks: like other macro tests, much of the content is compiler/environment dependent; exact builtin macro lists are especially fragile across toolchain upgrades.
- Study notes: useful for understanding that DWARF5 macro data can be partitioned by header/unit, and `readelf` is expected to dump each section independently.

## `sources/elfutils/tests/run-readelf-mixed-corenote.sh`
- Purpose: large architecture matrix for `readelf -n` on core files, covering ARM, s390/s390x, x86_64, AArch64, i686, x32, m68k, and riscv64 note decoding.
- Important mechanics: each fixture asserts exact decoding of note owners/types such as `PRSTATUS`, `PRPSINFO`, `SIGINFO`, `AUXV`, `FILE`, `FPREGSET`, architecture TLS/xstate/high-register/debug-watch notes, and per-arch register naming.
- Dependencies: `test-subr.sh`, many prebuilt core-file fixtures, `readelf`.
- Integration role: this is the main regression shield for note-parser coverage across ABI layouts, endianness/word-size differences, and Linux arch-specific note types.
- Risks: very fixture-specific and broad; a single formatting change in note printing can fail many lines. It verifies rendering, not semantic round-tripping. Coverage is limited to the included core note kinds.
- Study notes: the commented reproduction commands show each core file is intended as a real crash artifact, making this a practical ABI compatibility suite rather than synthetic unit data.

## `sources/elfutils/tests/run-readelf-multi-noline.sh`
- Purpose: checks line-table dumping when a multi-CU executable contains some compile units with `.debug_line` tables but no actual line statements.
- Important mechanics: first two tables (`a.c`, `b.c`) are expected to print `No line number statements.`; the third (`m.c`) still decodes normally in both raw and decoded modes.
- Dependencies: `test-subr.sh`, `testfile_multi_noline`, `readelf`.
- Integration role: guards formatting and control flow in `readelf` so empty tables are reported cleanly without breaking later CU decoding.
- Risks: narrow scenario, but a useful edge case because empty tables can trigger iterator bugs or awkward decoded output.
- Study notes: the decoded-line output intentionally emits CU headers for empty units with no row entries, which is the behavior being locked in.

## `sources/elfutils/tests/run-readelf-n.sh`
- Purpose: regression suite for `readelf -n` on note sections/segments, GNU property notes, GNU build attributes, ABI tags, build IDs, and custom property-note padding/layout across 32/64-bit LE/BE objects plus AArch64 properties.
- Important mechanics: covers section-vs-segment note walking, owner/type collision handling (`VERSION` vs GNU ABI tag semantics), `.gnu.build.attributes` rendering, and hand-written `.note.gnu.property` assembly validating padding/alignment rules and property decoding.
- Dependencies: `test-subr.sh`, many prebuilt note/property fixtures, `readelf`; comments include source snippets and assembler recipe for synthetic property notes.
- Integration role: this is the central note/property parser test outside core files, especially for GNU property ABI details that affect loaders, hardening, and architecture feature bits.
- Risks: some assertions depend on exact build IDs and producer-generated property payloads; the hand-authored GNU property tests are strong for format correctness but still cover only a few property IDs.
- Study notes: the paired 32/64-bit LE/BE object tests are specifically about note payload alignment rules, not just property pretty-printing.

## `sources/elfutils/tests/run-readelf-r-manyfuncs.sh`
- Purpose: smoke test for `readelf -r` on an object with more than 64K functions/sections.
- Important mechanics: runs `readelf -r` repeatedly on `manyfuncs.o` and greps for relocation targets `.y00000`, `.z00000`, `.y77777`, `.z77777`; comments explain this forces `elf_scnshndx` usage for large section indices.
- Dependencies: `test-subr.sh`, `${abs_top_builddir}/tests/manyfuncs.o`, shell `grep`, `readelf`.
- Integration role: validates section-symbol relocation name resolution when section indexes overflow the normal 16-bit field and require extended-section-index handling.
- Risks: only proves presence of a few representative names, not full relocation-table correctness; failures are binary yes/no with little diagnostic detail.
- Study notes: this is one of the few tests explicitly targeting ELF extended-section-index plumbing rather than DWARF decoding.

## `sources/elfutils/tests/run-readelf-ranges.sh`
- Purpose: focused regression suite for `readelf --debug-dump=ranges` over classic `.debug_ranges`, DWARF5 `.debug_rnglists`, and split DWARF skeleton usage.
- Important mechanics: mirrors the location-list style matrix with processed output, `-N`, `-U`, DWARF4 vs DWARF5 comparison, and split-dwarf `rnglists_base` behavior validated both via ranges output and an `info` dump of the skeleton CU attributes.
- Dependencies: `test-subr.sh`, `testfileloc`, `testfile-dwarf-4/5`, splitdwarf fixtures, `readelf`.
- Integration role: isolates range-list decoding from location-list complexity and specifically checks skeleton/DWO offset-table linkage in DWARF5 and older GNU split-dwarf.
- Risks: still offset- and fixture-sensitive; because expected output is textual, any formatting normalization change will break the test even if data interpretation is still correct.
- Study notes: the explicit `info` verification near the end is important context: it proves the second split DWARF CU’s `rnglists_base` is what makes the preceding range-list offsets meaningful.
