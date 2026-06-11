## `sources/elfutils/tests/run-funcretval.sh`
Purpose: regression test for the `tests/funcretval` helper on AArch64 return-value ABI decoding. It validates how libdw/libebl-backed logic classifies scalar, aggregate, HFA/HVA, vector, and complex return locations.

Important symbols/configuration: `testfiles funcretval_test_aarch64`; `testrun_compare ${abs_top_builddir}/tests/funcretval -e ...`; comments document the fixture build flags, including `-DAARCH64_BUG_1032854`, which intentionally removes `fun_vec_double_8`.

Dependencies/integration: depends on `test-subr.sh`, the built `funcretval` test binary, and a precompiled arch-specific fixture. Integration role is ABI conformance coverage for return-location decoding, not generic DWARF parsing.

Risks/study notes: the expected output is architecture- and compiler-build-sensitive; any ABI rule change or fixture rebuild drift will break the giant golden block. The `{0x50,0}`, `{0x70,0}`, `{0x90,0x40}`, `{0x93,size}` tuples are the key encoded location forms to study.

## `sources/elfutils/tests/run-funcscopes.sh`
Purpose: checks `funcscopes` output for inline scope reconstruction from DWARF, specifically an inline `incr` function inside `testfile25`.

Important symbols/configuration: `testrun_compare ${abs_builddir}/funcscopes -e testfile25 incr`; expected output includes CU range, inlined source extent, nested symbol `incr`, and local `x`.

Dependencies/integration: uses `test-subr.sh`, fixture `testfile25`, and built tool `funcscopes`. It exercises DIE/scope walking rather than line-table-only behavior.

Risks/study notes: expected paths include an absolute build path, so fixture reproducibility matters. This is a narrow but useful probe of inline DIE nesting and local variable reporting.

## `sources/elfutils/tests/run-get-aranges.sh`
Purpose: validates `get-aranges` against two fixtures by checking address-to-CU range lookup failures/successes and raw `.debug_aranges` entry decoding.

Important symbols/configuration: `testfiles testfile testfile2`; `testrun_compare ${abs_builddir}/get-aranges ...`; expected output mixes “not in range”, CU names, and decoded `[index] start/length/cu` entries.

Dependencies/integration: depends on fixture ELF/DWARF files and helper program `get-aranges`. Integration role is coverage for `dwarf_getaranges`-style APIs and CU lookup by address.

Risks/study notes: demonstrates that addresses near boundaries are intentionally tested. Good study point for legacy DWARF range tables vs absent coverage in some binaries.

## `sources/elfutils/tests/run-get-files.sh`
Purpose: exercises file-table extraction from DWARF line programs across classic DWARF, split DWARF (`.dwo`), DWP packages, and a custom `DW_LNE_define_file` case.

Important symbols/configuration: repeated `testrun_compare ${abs_builddir}/get-files ...`; custom tempfiles `files`, `define-files.out`, `get-files-define-file.out`; `testfile-define-file` comment explains manual line-program editing.

Dependencies/integration: depends on `get-files`, many prebuilt fixtures, shell tools `cat`/`echo`, and `test-subr.sh`. It covers file/directory tables across DWARF v4/v5, skeleton/split units, and package indexes.

Risks/study notes: many outputs encode format differences, especially DWARF5 where `file[0]` becomes the main source instead of `"???"`. The define-file tail is a targeted regression for extended line opcodes and dynamic file table growth.

## `sources/elfutils/tests/run-get-lines.sh`
Purpose: validates source line extraction with `get-lines` across normal binaries, CUs with zero lines, and DWP fixtures with dense inline-expanded line tables.

Important symbols/configuration: `testfiles testfile testfile2 testfilenolines`; multiple `testrun_compare` calls; expected lines include address, path, line/column, `is_stmt`, `end_seq`, `bb`, `prologue`, `epilogue`.

Dependencies/integration: uses `get-lines`, many fixtures, and `test-subr.sh`. Integration role is line-table decoding correctness, including empty tables and complex optimized C++/inline cases in DWP.

Risks/study notes: outputs are large and sensitive to compiler/debug producer details. The `testfilenolines` second CU with `0 lines` is the targeted edge case; the DWP sections show repeated addresses with multiple line states, important for inline/optimized code understanding.

## `sources/elfutils/tests/run-get-pubnames.sh`
Purpose: checks public name table traversal from `.debug_pubnames`-style data for two fixtures.

Important symbols/configuration: `testrun_compare ${abs_builddir}/get-pubnames testfile testfile2`; expected output includes index, symbol name, DIE offset, CU offset, CU name, and object name.

Dependencies/integration: depends on `get-pubnames` and the two fixture binaries. It covers name-to-DIE association through public name indexes.

Risks/study notes: `.debug_pubnames` is older DWARF indexing machinery; modern toolchains may omit or replace it. The test is mainly regression coverage for legacy consumers.

## `sources/elfutils/tests/run-get-units-invalid.sh`
Purpose: smoke-tests `get-units-invalid` against several fixture classes to ensure invalid/special DWARF unit handling does not fail.

Important symbols/configuration: sequential `testrun` invocations on `testfile-debug-types`, DWZ multi-file setup, PPC64 debug file, DWARF4/5 files, and `testrun_on_self`.

Dependencies/integration: relies on `get-units-invalid`, diverse prebuilt fixtures, and test harness helpers. It is a non-golden-output stability test.

Risks/study notes: because there is no expected stdout block, the signal is exit status only. Useful as a broad crash/regression guard for malformed or unusual unit layouts.

## `sources/elfutils/tests/run-get-units-split.sh`
Purpose: validates split-unit discovery, especially skeleton CUs that link to split DWARF content.

Important symbols/configuration: plain `testrun` calls for broad coverage; `testrun_compare` blocks for `testfile-splitdwarf-4/5` and DWP overflow fixtures; key strings are `Got cudie unit_type: 4` and `Found a skeleton unit, with split die:`.

Dependencies/integration: depends on `get-units-split`, `test-subr.sh`, split DWARF fixtures, self-test helpers, and DWP package fixtures. Integration role is CU/unit-type and skeleton linkage coverage.

Risks/study notes: explicit comment says only two files actually contain skeleton units, so expected output is intentionally selective. Good place to study unit type 4 semantics and DWP index interaction.

## `sources/elfutils/tests/run-getphdrnum.sh`
Purpose: regression for extended ELF program-header counts (`PN_XNUM`) via both `readelf -h` display and `getphdrnum` helper.

Important symbols/configuration: a long comment shows the Python generator for `testfile-phdrs.elf`, with `e_phnum = 0xFFFF` and true count stored in section header `sh_info = 66000`. Two `testrun_compare` blocks validate both display and numeric extraction.

Dependencies/integration: depends on `src/readelf`, `getphdrnum`, and the synthetic ELF fixture. This is ABI/binary-tooling relevant because extended header count handling is a core ELF edge case.

Risks/study notes: the fixture is hand-constructed, so parser tolerance matters. The main study point is ELF extended numbering and the fallback to section-header metadata.

## `sources/elfutils/tests/run-getsrc-die.sh`
Purpose: checks address-to-source lookup through `dwarf_addrdie` + `dwarf_getsrc_die`, matching behavior expected from `addr2line`/`dwfl_module_getsrc`.

Important symbols/configuration: three expected-output tempfiles (`good1.out`, `good2.out`, `good3.out`); tests run both with original fixtures and after `objcopy --remove-section .debug_aranges`.

Dependencies/integration: uses `getsrc_die`, `objcopy`, several inline-heavy fixtures, tempfiles, and `test-subr.sh`. It validates fallback from `.debug_aranges` to other lookup paths.

Risks/study notes: early `objcopy ... || exit 0` means the stripped-aranges half is skipped if the host toolchain cannot edit fixtures. The main edge case is lookup correctness without `.debug_aranges`.

## `sources/elfutils/tests/run-large-elf-file.sh`
Purpose: stress/regression suite for very large ELF files (>4GB) plus DWP CU-index-overflow fixtures.

Important symbols/configuration: environment gating for 64-bit host/binary, disk space, memory, and disk throughput; helper `test_file()` mutates fixtures with `addsections`, then runs `readelf`, `strip`, `elflint`, `unstrip`, and `elfcmp`. Later blocks validate overflowed CU/DWP section info and split-unit recovery.

Dependencies/integration: heavy dependence on built tools (`addsections`, `readelf`, `strip`, `elflint`, `unstrip`, `elfcmp`, `cu-dwp-section-info`, `get-units-split`), shell tools (`stat`, `free`, `dd`, `timeout`), and large fixtures.

Risks/study notes: highly environment-sensitive and expensive; intentionally skips under inadequate resources. The overflow fixtures are especially relevant for 64-bit offset arithmetic and DWP index parsing robustness.

## `sources/elfutils/tests/run-lfs-symbols.sh`
Purpose: checks that built binaries avoid non-LFS glibc symbol usage when `_FILE_OFFSET_BITS` is enabled.

Important symbols/configuration: early guard on `config.h`; `LFS_FORMAT` AWK script filters undefined symbols from `nm -u` against `${abs_srcdir}/lfs-symbols`; `makeprint()` queries Automake variables; `testrun_lfs()` reports offenders.

Dependencies/integration: depends on `config.h`, `src/nm`, `make`, `gawk`, the `lfs-symbols` allow/deny list, and both normal/test program build products. It is a build-wide policy audit, not just a single-tool test.

Risks/study notes: relies on Makefile variables and symbol naming conventions, so build-system drift can break it. The initial negative control `testfile-nolfs` is important: if detection fails there, the test aborts with exit 99.

## `sources/elfutils/tests/run-line2addr.sh`
Purpose: validates reverse mapping from source line to code address via `line2addr` on several fixtures.

Important symbols/configuration: `line2addr -e <file> file:line ...`; expected outputs show either absolute addresses or section-relative forms like `(.text)+0x...` and multiple matches for the same line.

Dependencies/integration: depends on `line2addr`, five fixture files, and `test-subr.sh`. Integration role is the inverse of `addr2line`, stressing ambiguous/multi-match source lines.

Risks/study notes: demonstrates that a single source line may map to multiple instruction addresses. Boundary handling is visible where nonexistent lines still resolve to nearby statements (for example `b.c:1 -> ...:4`).

## `sources/elfutils/tests/run-linkmap-cut.sh`
Purpose: regression for stack unwinding/symbolization from a deliberately truncated core-file link map.

Important symbols/configuration: comments explain `_r_debug.r_map` was patched and `NT_FILE` paths relativized. `stack --core=... -e ... -m >bt || true` tolerates nonzero exit, then `grep` asserts the top two frames.

Dependencies/integration: depends on `src/stack`, fixture executable/core/shared object, `grep`, and `test-subr.sh`. It validates fallback behavior when the dynamic loader link map is incomplete.

Risks/study notes: this is brittle to backtrace formatting changes. Important edge case: the test allows `stack` to partially fail as long as essential symbolization survives.

## `sources/elfutils/tests/run-low_high_pc-dw-form-indirect.sh`
Purpose: smoke-tests `low_high_pc` on a BOLT-processed fixture that uses `DW_FORM_indirect`.

Important symbols/configuration: only `testfiles testfile-dw-form-indirect` and `testrun ${abs_builddir}/low_high_pc -e ...`.

Dependencies/integration: depends on `low_high_pc`, the special fixture, and `test-subr.sh`. Integration role is minimal regression coverage for attribute decoding under indirect forms.

Risks/study notes: no golden output means pass/fail is exit status only. The value is in ensuring indirect-form decoding reaches low/high PC logic without crashing.

## `sources/elfutils/tests/run-low_high_pc.sh`
Purpose: checks low/high PC extraction on a simple binary, the test binary itself, split DWARF executables, and the tool on itself.

Important symbols/configuration: `testrun ${abs_builddir}/low_high_pc -e ...`; includes `testrun_on_self ${abs_builddir}/low_high_pc -e`.

Dependencies/integration: depends on `low_high_pc`, split-DWARF fixtures, and harness helpers. It validates low/high PC handling across normal and split DWARF inputs.

Risks/study notes: this is broad smoke coverage with no expected stdout. Self-tests increase confidence that relocations and real build outputs work, not just canned fixtures.

## `sources/elfutils/tests/run-macro-test.sh`
Purpose: verifies that `readelf --debug-dump=info` reports the correct macro attribute kind for DWARF4 macro encodings.

Important symbols/configuration: checks `macro_info` for `testfile-macinfo` and `GNU_macros` for `testfile-macros`; uses a shared tempfile `readelf.macros.out` and manual `status` accumulation.

Dependencies/integration: depends on `src/readelf`, grep, and two macro-enabled fixtures built with different GCC flags. Integration role is coverage for `.debug_macinfo` vs GNU macro tables.

Risks/study notes: narrow textual regression only. The distinction between strict DWARF and GNU extensions is the whole point.

## `sources/elfutils/tests/run-native-test.sh`
Purpose: exercises backend/native unwinding/register support against the running host by attaching to real native processes.

Important symbols/configuration: builds a trivial looping program from generated `native.c`; `native_test()` runs each tool against itself (`-e`), the current shell (`-p $$`), and the spawned `native` process. Tested tools: `allregs`, `funcretval`.

Dependencies/integration: depends on a working host C compiler, process control (`kill`, `wait`, `trap`), and the two built tools. This is integration coverage for host backend completeness.

Risks/study notes: highly platform/environment dependent; comments explicitly say missing backend support should fail here. Cleanup logic is important because the test intentionally spawns a persistent process.

## `sources/elfutils/tests/run-next-cfi-self.sh`
Purpose: self-smoke test for `next_cfi` and the underlying `dwarf_next_cfi` iteration path.

Important symbols/configuration: single `testrun_on_self ${abs_builddir}/next_cfi`.

Dependencies/integration: depends on the built `next_cfi` binary and harness self-test helper. It is a minimal sanity check rather than deep golden-output validation.

Risks/study notes: no output matching means only crashes/regressions are caught. Useful mostly as a toolchain/build sanity probe.

## `sources/elfutils/tests/run-next-cfi.sh`
Purpose: validates CFI section iteration over `.eh_frame` and `.debug_frame` on multiple architectures.

Important symbols/configuration: fixtures for x86, ARM, AArch64, PPC32, PPC64; expected output lists CIE/FDE offsets and augmentation strings.

Dependencies/integration: depends on `next_cfi`, architecture-specific fixtures, and `test-subr.sh`. Integration role is explicit coverage for `dwarf_next_cfi` traversal and section parsing across ABIs.

Risks/study notes: offsets and augmentation strings are exact, so fixture drift breaks the test. Good study material for architecture-specific CFI layout differences, especially dual-CIE patterns on PPC64.

## `sources/elfutils/tests/run-next-files.sh`
Purpose: same conceptual coverage as `run-get-files.sh`, but through `dwarf_next_lines`-style iteration implemented by `next-files`.

Important symbols/configuration: expected output keys on `off = <line-table-offset>` instead of CU metadata; includes classic, split DWARF, DWP, and stripped-to-`.debug_line`-only fixtures.

Dependencies/integration: depends on `next-files`, many fixtures, and `test-subr.sh`. It validates iteration over successive line tables independent of CU-walking APIs.

Risks/study notes: notable edge case is `dirs[0] = (null)` with only `.debug_line` retained. DWARF4 vs DWARF5 file-table conventions again show up in `file[0]`.

## `sources/elfutils/tests/run-next-lines.sh`
Purpose: line-table regression suite parallel to `run-get-lines.sh`, but using `dwarf_next_lines` iteration semantics.

Important symbols/configuration: expected output is grouped by `off = <line-table-offset>` and line count. Covers normal fixtures, a zero-line CU, `.debug_line`-only stripped input, and DWP fixtures.

Dependencies/integration: depends on `next-lines`, many fixtures, and `test-subr.sh`. Integration role is cross-checking alternate line-table traversal APIs against the same semantic expectations.

Risks/study notes: large expected blocks are fragile. The stripped-input case is valuable because paths become relative without `comp_dir`.

## `sources/elfutils/tests/run-nm-self.sh`
Purpose: matrix smoke-test for `src/nm` option combinations on ELF REL, EXEC, and DYN files built from elfutils itself.

Important symbols/configuration: loops over `--debug-syms`, `--defined-only`, `--dynamic`, `--extern-only`; output format variants; sorting variants; skips `--dynamic` for ET_REL and bitcode files via `is_obj_bitcode`.

Dependencies/integration: depends on `src/nm`, the build outputs `nm.o`, `nm`, `libelf.so`, and the harness helper. This is broad CLI coverage rather than symbol-content verification.

Risks/study notes: no golden output means failures are mainly crashes or option-handling errors. The nested option matrix is useful for catching combinatorial regressions.

## `sources/elfutils/tests/run-nm-syms.sh`
Purpose: verifies `nm` symbol classification/formatting on curated 32-bit and 64-bit object files containing globals, locals, COMMON, TLS, weak, unique, undefined, and function symbols.

Important symbols/configuration: three format modes per file (`bsd`, `posix`, `sysv`); fixtures `testfilesyms32` and `testfilesyms64`; comments document the synthetic C source used to generate symbols like `NUM0`, `SYM8`, `FUN4`.

Dependencies/integration: depends on `src/nm` and two fixture objects. Integration role is symbol-table presentation correctness across word sizes and output modes.

Risks/study notes: this is strong ABI/binary-tooling coverage because type/class mapping is exact. The GNU unique object (`u`) and TLS cases are especially worth studying.

## `sources/elfutils/tests/run-nvidia-extended-linemap-libdw.sh`
Purpose: validates libdw handling of NVIDIA/CUDA extended line maps with inline context stacks.

Important symbols/configuration: `tests/nvidia_extended_linemap_libdw`; expected output lists raw addresses, source locations, and nested “inlined at” frames for `foo`, `bar`, and `_Z1aPiS_S_`.

Dependencies/integration: depends on CUDA-generated fixture `testfile_nvidia_linemap` and a specialized test binary. Integration role is nonstandard producer compatibility coverage.

Risks/study notes: highly producer-specific and likely brittle if NVIDIA encoding changes. The nested inline-context output is the key study target.

## `sources/elfutils/tests/run-nvidia-extended-linemap-readelf.sh`
Purpose: textual verification of `readelf --debug-dump=line` on the same NVIDIA extended line-map fixture.

Important symbols/configuration: expected output includes line-table header, directory/file tables, standard opcodes, and producer-specific `extended opcode 144: set inlined context ...`.

Dependencies/integration: depends on `src/readelf` and the CUDA fixture. It complements the libdw-side test by checking raw decode/display of the custom line-program extensions.

Risks/study notes: this is specialized compatibility coverage, not generic DWARF behavior. The extended opcode 144 interpretation is the most important detail.

## `sources/elfutils/tests/run-peel-type.sh`
Purpose: checks `peel_type` behavior for reducing typedef/qualified/composite types to underlying raw DWARF tags.

Important symbols/configuration: runs `peel_type -e` on three object fixtures; expected output maps names like `c`, `v`, `sa`, `d3d`, `f`, `b` to raw tags such as `base_type`, `pointer_type`, `array_type`, `structure_type`.

Dependencies/integration: depends on `peel_type` and three size/type fixtures. Integration role is type-unwrapping regression coverage.

Risks/study notes: output is intentionally compact; meaning comes from the fixture generator referenced in comments. `testfile-sizes3.o` adds extra coverage for nested arrays and more primitive types.

## `sources/elfutils/tests/run-prelink-addr-test.sh`
Purpose: extensive regression suite for `addr2line` against prelinked executables/shared objects, stripped binaries, shifted mappings, and missing section headers/debug links.

Important symbols/configuration: synthetic `/proc/<pid>/maps`-style tempfiles (`testmaps52-32`, etc.); tests cover `-S -M` map-based lookup and normal `-e` lookup. Comments explain how prelink and stripping altered each fixture.

Dependencies/integration: depends on `src/addr2line`, many prebuilt `.so`/`.debug`/prelink fixtures, symlinked debug files, and shell file generation. Integration role is crucial DWFL mapping correctness under prelink-induced address skew.

Risks/study notes: very ABI/tooling relevant and brittle to symbolization formatting. Key edge cases are REL vs RELA adjustments, missing section headers with PT_DYNAMIC fallback, and section shuffling where `.text` remains stable.

## `sources/elfutils/tests/run-pt_gnu_prop-tests.sh`
Purpose: validates `readelf -ln` and `elflint --gnu` handling of `PT_GNU_PROPERTY` and GNU property notes on x86 and x86-32.

Important symbols/configuration: fixtures `testfile_pt_gnu_prop` and `testfile_pt_gnu_prop32`; expected output includes `GNU_PROPERTY` program header and decoded `X86 FEATURE_1_AND: ... IBT SHSTK`.

Dependencies/integration: depends on `src/readelf`, `src/elflint`, and two stripped binaries. Integration role is ELF program-header and note decoding coverage for CET-related GNU properties.

Risks/study notes: property decoding is toolchain-sensitive. This is ABI/binary-tooling focused because PT_GNU_PROPERTY affects loader/security semantics.

## `sources/elfutils/tests/run-ranlib-test.sh`
Purpose: ensures running `ranlib` on an archive without symbol index need does not modify the archive.

Important symbols/configuration: writes a minimal archive literal to `ranlib-test.a`, copies it, runs `src/ranlib`, then `cmp`s the result.

Dependencies/integration: depends on `src/ranlib`, `cmp`, tempfiles, and `test-subr.sh`. Integration role is conservative behavior testing for trivial archives.

Risks/study notes: the archive is hand-constructed ASCII `ar` content; no symbol table should be added. Good minimal regression for “no-op when appropriate”.

## `sources/elfutils/tests/run-ranlib-test2.sh`
Purpose: compares `ranlib` output on a real fixture archive against a preindexed reference.

Important symbols/configuration: parameters `original`, `indexed`, optional `noindex`; after `ranlib`, the script blanks 12 bytes at offset 24 with `dd` to normalize timestamp differences unless `noindex` is set.

Dependencies/integration: depends on `src/ranlib`, fixture archives, `dd`, and `cmp`. It is the core reusable body for later ranlib tests.

Risks/study notes: timestamp normalization is the main subtlety. The script assumes archive layout stability enough that offset 24 is the index date field.

## `sources/elfutils/tests/run-ranlib-test3.sh`
Purpose: specialization of `run-ranlib-test2.sh` for `testfile20`/`testfile20.index`.

Important symbols/configuration: sets `original=testfile20`, `indexed=testfile20.index`, then sources `run-ranlib-test2.sh`.

Dependencies/integration: depends entirely on the shared script and named fixtures. Integration role is just another archive-format regression instance.

Risks/study notes: behavior inherits from test2; the only unique detail is fixture selection.

## `sources/elfutils/tests/run-ranlib-test4.sh`
Purpose: specialization of `run-ranlib-test2.sh` for a fixture where `noindex=1`, so timestamp normalization is skipped.

Important symbols/configuration: `original=testfile21`, `indexed=testfile21.index`, `noindex=1`.

Dependencies/integration: same as test2/test3. It targets a variant archive/index scenario where the index date handling differs.

Risks/study notes: the `noindex` path is the only behavior difference and is worth tracing if ranlib index generation changes.

## `sources/elfutils/tests/run-readelf-A.sh`
Purpose: validates `readelf -A` object-attribute decoding for ARM `.ARM.attributes` and GNU `.gnu.attributes` on PowerPC and SPARC.

Important symbols/configuration: fixtures `testfilearm`, `testfileppc32attrs.o`, `testfilesparc64attrs.o`, `testfileppc64attrs.o`; expected attributes include ARM EABI tags and GNU target-specific attributes like `GNU_Power_ABI_Vector` and `GNU_Sparc_HWCAPS`.

Dependencies/integration: depends on `src/readelf` and prebuilt object fixtures. Integration role is architecture-specific attribute note decoding.

Risks/study notes: strong coupling to target-specific attribute tables. Good study material for how readelf names and formats non-DWARF metadata.

## `sources/elfutils/tests/run-readelf-Dd.sh`
Purpose: checks `readelf -Dd` dynamic-segment printing, specifically without section-link annotation.

Important symbols/configuration: fixture `testlib_dynseg.so`; expected output shows 23 dynamic entries with segment address/offset and tags like `PLTGOT`, `JMPREL`, `VERNEEDNUM`.

Dependencies/integration: depends on `src/readelf` and the shared library fixture. It complements `run-readelf-d.sh` by exercising the `-D` variant output mode.

Risks/study notes: output differs subtly from `-d`; the missing “Link to section” line is intentional. Useful for CLI-format regression, not parser depth.

## `sources/elfutils/tests/run-readelf-addr.sh`
Purpose: validates `readelf --debug-dump=addr` on split-DWARF address tables for DWARF4 GNU Fission and DWARF5.

Important symbols/configuration: fixtures `testfile-splitdwarf-4` and `testfile-splitdwarf-5`; expected output contrasts table headers, offsets, and `Addresses start at offset` semantics (`0x0` vs `0x8`/`0xa8`).

Dependencies/integration: depends on `src/readelf` and split-DWARF fixtures. Integration role is `.debug_addr` decoding across format generations.

Risks/study notes: this is a useful comparative test for real header-layout differences between DWARF4 Fission and DWARF5. Address-to-symbol annotations also verify symbol resolution in dumps.

## `sources/elfutils/tests/run-readelf-aranges.sh`
Purpose: checks both raw and decoded display of `.debug_aranges` in `readelf`.

Important symbols/configuration: fixture `testfilefoobarbaz`; `--debug-dump=aranges` prints per-table ranges and CU offsets, while `--debug-dump=decodedaranges` flattens entries into start/length/CU DIE offsets.

Dependencies/integration: depends on `src/readelf` and a multi-CU optimized fixture. Integration role is pretty-printer correctness for aranges.

Risks/study notes: the source comments show constructors and optimized functions, explaining why several noncontiguous ranges exist. Good study case for multi-CU aranges layout.

## `sources/elfutils/tests/run-readelf-arm-flags.sh`
Purpose: verifies ELF header flag decoding for an ARM executable.

Important symbols/configuration: single fixture `testfile-arm-flags`; expected header line is `Flags: Version5 EABI, hard-float ABI`.

Dependencies/integration: depends on `src/readelf` and the ARM fixture. Integration role is ELF e_flags interpretation for ARM.

Risks/study notes: very narrow regression, but important because ARM ABI flags affect loader/tool interpretation.

## `sources/elfutils/tests/run-readelf-compressed-zstd.sh`
Purpose: checks transparent reading of externally zstd-compressed ELF input by comparing `readelf -a` output before and after compression.

Important symbols/configuration: gated by `#define USE_ZSTD` in `config.h`; compresses `hello_i386.ko` to `.zst`, runs `readelf`, then `diff -u`s outputs.

Dependencies/integration: depends on zstd support in elfutils, external `zstd`, `src/readelf`, and a kernel-module fixture. Integration role is compressed-input handling.

Risks/study notes: relies on external compressor availability and deterministic readelf output. No golden output; equivalence is the whole test.

## `sources/elfutils/tests/run-readelf-compressed.sh`
Purpose: bzip2 analog of the zstd compressed-input test.

Important symbols/configuration: gated by `#define USE_BZLIB`; compresses `hello_i386.ko` to `.bz2` and diffs `readelf -a` output pre/post compression.

Dependencies/integration: depends on bzip2 support, external `bzip2`, `src/readelf`, and the same fixture. It covers another compressed-input path.

Risks/study notes: same structure and risks as the zstd test. The value is in codec-specific decompression plumbing.

## `sources/elfutils/tests/run-readelf-const-values.sh`
Purpose: regression for signed/unsigned display of `DW_AT_const_value` in `readelf --debug-dump=info`.

Important symbols/configuration: fixture `testfile-const-values.debug`; expected dump includes signed values and parenthesized reinterpretations for unsigned-encoded constants, e.g. `254 (-2)` and `18446744073709551615 (-1)`.

Dependencies/integration: depends on `src/readelf` and a curated mixed DWARF4/DWARF5 fixture. Integration role is semantic presentation of constant values based on pointed-to type encoding.

Risks/study notes: this is formatting- and type-resolution-sensitive. The paired compile units intentionally mix DWARF versions and signedness cases.

## `sources/elfutils/tests/run-readelf-cu-index.sh`
Purpose: validates `readelf --debug-dump=cu_index` on DWP package index sections for DWARF4 and DWARF5.

Important symbols/configuration: fixtures `testfile-dwp-4.dwp`, `testfile-dwp-5.dwp`; expected output prints `.debug_cu_index` and `.debug_tu_index` metadata, slots, offset tables, and size tables.

Dependencies/integration: depends on `src/readelf` and DWP fixtures. Integration role is package-index decoding, including version-specific column layouts.

Risks/study notes: marked Copyright 2026, suggesting relatively new coverage. Particularly useful for studying DWP hash-slot tables and v4/v5 column differences (`rngs` column added in v5).

## `sources/elfutils/tests/run-readelf-d.sh`
Purpose: checks standard `readelf -d` dynamic-segment output including the linked string-table section reference.

Important symbols/configuration: fixture `testlib_dynseg.so`; expected header includes `Link to section: [ 3] '.dynstr'` plus the same 23 dynamic entries seen in `-Dd`.

Dependencies/integration: depends on `src/readelf` and the shared library fixture. Integration role is CLI-format regression for dynamic segment dumps.

Risks/study notes: narrow textual coverage. Best read together with `run-readelf-Dd.sh` to see output-mode differences.

## `sources/elfutils/tests/run-readelf-discr.sh`
Purpose: validates discriminant/variant-part display in Ada DWARF, including signed and modular range cases plus generated `dwarf_procedure` expressions.

Important symbols/configuration: fixtures `testfile-rng.debug` and `testfile-urng.debug`; expected output includes `variant_part`, `variant`, `discr_list`, `discr_value`, and stack-machine expression bodies.

Dependencies/integration: depends on `src/readelf` and two Ada-generated debug files. Integration role is DWARF pretty-printing for Ada variant records and encoded discriminants.

Risks/study notes: specialized language-specific coverage. The nested variant structure and embedded DWARF procedures are the important study areas.

## `sources/elfutils/tests/run-readelf-dw-form-indirect.sh`
Purpose: detailed regression for `readelf --debug-dump=info` on a BOLT-rewritten binary that uses `DW_FORM_indirect` extensively.

Important symbols/configuration: fixture `testfile-dw-form-indirect`; large expected info dump spans primitive/base types, libc structure types, abstract/inlined subroutines, ranges, locations, and GNU call-site info.

Dependencies/integration: depends on `src/readelf` and a post-processed optimization fixture described in comments. Integration role is broad DWARF info-dump correctness when indirection forms and rewritten layout coexist.

Risks/study notes: very large golden output is fragile, but it exercises many subsystems at once: form decoding, inlining, location lists, ranges, and GNU extensions. This is one of the richer fixtures in the set for studying optimized/debug-rewritten binaries.
