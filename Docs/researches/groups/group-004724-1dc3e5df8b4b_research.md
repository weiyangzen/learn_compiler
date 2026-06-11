## `sources/elfutils/tests/run-addrcfi.sh`
- Purpose: regression test for the `addrcfi` helper, verifying address-to-CFI decoding across many architectures and across both `.eh_frame` and `.debug_frame`.
- Important symbols/configuration: sources `test-subr.sh`; uses `testfiles` and `testrun_compare`; invokes `${abs_builddir}/addrcfi -e <file> <address>`. Expected output checks range selection, return-address register, CFA expression, and per-register unwind rules.
- Coverage visible here: `EM_386`, `EM_X86_64`, `EM_PPC`, `EM_PPC64`, `EM_S390` 32/64, `EM_ARM`, `EM_AARCH64`, x32, and `EM_CSKY`. It explicitly tests cases where only one of `.eh_frame` or `.debug_frame` has matching CFI.
- Dependencies/integration role: depends on architecture-specific register naming and default ABI CFI supplied by elfutils backends; this is effectively an integration test for DWARF CFI lookup, frame-section selection, and register-rule pretty-printing.
- Risks/study notes: extremely brittle by design because expected output includes exact register inventories and names. Good file to study backend-specific unwind conventions and section precedence/missing-section behavior. The PPC blocks also show intentional asymmetry between debug and exception unwind data.

## `sources/elfutils/tests/run-addrname-test.sh`
- Purpose: validates `addr2line` symbol-name resolution behavior, especially for symbol extents, anonymous gaps, maps/core lookups, weak/local/global conflicts, and function descriptors.
- Important symbols/configuration: calls `${abs_top_builddir}/src/addr2line` with `-f`, `-S`, `-M`, `--core`, and `-x`. Builds a synthetic `testmaps` file with `/proc/<pid>/maps`-style entries and uses many prebuilt `testfile*` fixtures.
- Coverage visible here: plain symbol lookup, offset rendering (`name+0xN`), fallback to `(.text)+offset`, selection among overlapping sized/sizeless symbols, core/vdso lookups, PPC64 `.opd` handling, and address translation through memory maps.
- Dependencies/integration role: integrates addr2line symbol lookup with ELF symbol tables, core-file mappings, and special-section handling. The commented assembly snippets explain the exact fixture layout the golden output expects.
- Risks/study notes: outputs include hardcoded source paths from build machines, so tests are path-sensitive but intentionally golden. The symbol-selection rules around zero-sized and overlapping symbols are subtle; this script is a good map of elfutils’ intended precedence rules.

## `sources/elfutils/tests/run-addrscopes.sh`
- Purpose: tests `addrscopes`, which reports lexical/function scopes and visible variables for a given machine address.
- Important symbols/configuration: sources `test-subr.sh`; runs `${abs_builddir}/addrscopes -e <file> <address>` against `testfile22` and `testfile24`; uses `test_cleanup` between fixture sets.
- Coverage visible here: normal scope nesting (`global` -> `function` -> locals) and inline-subroutine handling with concrete plus abstract variables (`x`, `y`, and their abstract origins).
- Dependencies/integration role: integration test for DWARF DIE traversal, PC-range lookup, inline attribution, and variable-location display.
- Risks/study notes: expected output includes DIE tags/offsets and source paths, so it is tightly coupled to debug-info shape. Useful for learning how elfutils surfaces DWARF scope trees and distinguishes concrete vs abstract inline variables.

## `sources/elfutils/tests/run-aggregate-size.sh`
- Purpose: verifies `aggregate_size`, which computes sizes for variables/types from DWARF type information rather than from C source directly.
- Important symbols/configuration: runs `${abs_builddir}/aggregate_size -e <object>` on four object fixtures. Comments document the source declarations used to generate the fixtures, including qualifiers, arrays, structs, typedef chains, and a hand-crafted object.
- Coverage visible here: scalar sizes, pointer sizes, struct layout, array multiplication, multidimensional arrays, qualifier-insensitive sizing, typedef propagation, and one crafted nonstandard case yielding `v size 257`.
- Dependencies/integration role: exercises DWARF type graph interpretation and byte-size calculation across compiler outputs from GCC and Clang.
- Risks/study notes: LP64 assumptions are explicit in comments, so the test is architecture-model specific. The hand-crafted `testfile-sizes4.o` likely probes edge-case DWARF encoding not reliably emitted by compilers.

## `sources/elfutils/tests/run-all-dwarf-ranges.sh`
- Purpose: regression test for `all-dwarf-ranges`, validating enumeration of address ranges for DWARF DIEs, including split DWARF and DWP packaging.
- Important symbols/configuration: runs `${abs_builddir}/all-dwarf-ranges` on `.debug` files with companion `.dwo` files and on executables using `.dwp`; comments document the exact compiler/linker/strip steps for DWARF 4 and DWARF 5 fixtures.
- Coverage visible here: CU DIE ranges, subprogram/inlined-subroutine ranges, discontiguous ranges, split DWARF (`-gsplit-dwarf`), DWP aggregation, and differences between DWARF 4 and 5 encodings.
- Dependencies/integration role: integration point between ELF executable/debug companion files and libdw range resolution across external debug objects and packaged split units.
- Risks/study notes: relies on exact DIE naming and range splitting decisions from compiler-generated DWARF, so small producer changes can break goldens. Especially useful for studying how elfutils materializes `DW_AT_ranges`/range lists across split-debug storage formats.

## `sources/elfutils/tests/run-alldts.sh`
- Purpose: validates `alldts`, a generator for a test ELF containing a broad set of dynamic tags, by inspecting it with `readelf -d`.
- Important symbols/configuration: creates temporary `testfile-alldts`, runs `${abs_builddir}/alldts`, then checks `${abs_top_builddir}/src/readelf -d` output. The golden output covers 66 dynamic entries with many sentinel values like `0xdeadbeef` and `3735928559`.
- Coverage visible here: common dynamic tags (`NEEDED`, `STRTAB`, `SYMTAB`, `RELA*`) plus GNU/less common tags (`GNU_HASH`, `FEATURE_1`, `FLAGS_1`, `TLSDESC_*`, `AUDIT`, `AUXILIARY`, etc.).
- Dependencies/integration role: tests both generation of a dense dynamic table and readelf’s decoding/pretty-printing of tag semantics and flag bitsets.
- Risks/study notes: this is effectively a compatibility matrix for dynamic-tag decoding. It is brittle to formatting changes in `readelf`, but very useful when auditing support for uncommon DT_* entries and flag rendering.

## `sources/elfutils/tests/run-allfcts-multi.sh`
- Purpose: tests `allfcts` against DWZ multi-file/alternate-debug setups and guards against infinite recursion/offset loops.
- Important symbols/configuration: uses fixtures `libtestfile_multi_shared.so`, `testfile_multi_main`, `testfile_multi.dwz`, `testfile-dwzstr`, `testfile-dwzstr.multi`, plus `test-offset-loop` and its alt file. Captures one run through `head -n 20` into `allfcts.out`.
- Coverage visible here: function enumeration across multiple related binaries, DWZ shared debug data, alternate debug file discovery, and robustness when cyclic/looping offset references exist.
- Dependencies/integration role: integration test for libdw alternate-file resolution and `allfcts`’ traversal of shared DWARF data across main/shared objects.
- Risks/study notes: the `head` pipeline indicates a historical risk of nontermination. The second half also documents that `allfcts`’ explicit alt-file mechanism is weak, and that fallback discovery by libdw is relied upon.

## `sources/elfutils/tests/run-allfcts.sh`
- Purpose: core regression suite for `allfcts`, verifying enumeration of functions from DWARF across ordinary binaries, nested functions, C++ methods, LTO outputs, and DWARF5 line tables.
- Important symbols/configuration: runs `${abs_builddir}/allfcts` over several fixture groups. Comments describe the source programs used to build nested-function, class-method, and LTO samples.
- Coverage visible here: baseline function listing with source line numbers, GNU C nested functions, C++ member functions, duplicate/varied ordering from different GCC LTO versions, and DWARF5 `.debug_line` file-table index 0 handling.
- Dependencies/integration role: integration test for libdw function DIE scanning plus source/line attribution across multiple producer styles and optimization/LTO transformations.
- Risks/study notes: expected outputs show compiler-version-specific behavior, especially for LTO where ordering/duplication differs across GCC 8/9/10. This script is a compact guide to real producer quirks that elfutils intentionally tolerates rather than normalizes.
