## `sources/binutils-gdb/configure.ac`
- Purpose: top-level Autoconf driver for the combined binutils/gdb/gcc tree. It classifies subdirectories into build/host/target buckets, decides which components are configurable for a given build-host-target triple, and emits the root `Makefile` plus propagated subconfigure arguments.
- Important symbols/configuration: `build_libs`, `build_tools`, `host_libs`, `host_tools`, `target_libraries`, `target_tools`; mutable filters `skipdirs` and `noconfigdirs`; feature knobs such as `--enable-gold`, `--enable-ld`, `--enable-lto`, `--enable-bootstrap`, `--enable-pgo-build`, `--enable-host-pie`, `--enable-host-shared`, language selection via `enable_languages`, and dependency probes for GMP/MPFR/MPC/isl.
- Dependencies: heavy use of local M4 macros from `config/*.m4`, libtool macros, shell utilities (`sed`, `awk`, `grep`, `tar`), and per-subproject helper files like `configure.tgt`, `configure.srv`, `config-lang.in`. It also tests external toolchains and math libraries.
- Integration role: central policy engine for the whole source tree. It determines which directories enter `configdirs`/`build_configdirs`/`target_configdirs`, computes tool variables like `CC_FOR_BUILD` and `CC_FOR_TARGET`, generates serialized configure dependencies, and passes ABI/toolchain-critical flags such as `FLAGS_FOR_TARGET`, `PICFLAG`, plugin options, sysroot/debug-prefix maps, and bootstrap stage flags.
- Risks: very stateful shell logic with many target-specific exclusions; order of directory lists matters for configuration serialization; quoting is delicate when re-exporting configure arguments; adding/removing a component can silently affect cross/native defaults, bootstrap legality, or target library selection.
- Study notes: follow the lifecycle `initial lists -> skip/noconfig pruning -> host/target/tool argument synthesis -> Makefile substitutions`. The language scan over `gcc/*/config-lang.in` and the GMP/MPFR/MPC detection blocks are especially important for understanding why entire frontend/runtime families appear or disappear.

## `sources/binutils-gdb/contrib/check_GNU_style.py`
- Purpose: thin CLI entrypoint for GNU style checking on a patch file or stdin.
- Important symbols/configuration: `argparse` options `file` and `--format` with `stdio`/`quickfix`; `main()` dispatches to `check_GNU_style_file`.
- Dependencies: standard library plus `check_GNU_style_lib.check_GNU_style_file`.
- Integration role: user-facing wrapper around the library so contributors can run style checks from scripts or editors.
- Risks: minimal error handling beyond argument parsing; file open uses `newline='\n'`, assuming diff input is newline-normalized.
- Study notes: nearly all logic lives in the companion library; this file only defines invocation shape.

## `sources/binutils-gdb/contrib/check_GNU_style_lib.py`
- Purpose: patch-oriented GNU coding-style checker plus a small unit-test harness for some checks.
- Important symbols/configuration: dynamic dependency loader `import_pip3`, error container `CheckError`, check classes like `LineLengthCheck`, `TrailingWhitespaceCheck`, `FunctionParenthesisCheck`, `BracesOnSeparateLineCheck`, and main worker `check_GNU_style_file(file, format)`. Style policy is encoded as regexes and constants like `ts = 8`, `limit = 80`.
- Dependencies: third-party `termcolor` and `unidiff`; standard `re`, `sys`, `unittest`, `itertools.groupby`.
- Integration role: parses unified diffs with `PatchSet`, inspects only added lines from added/modified files, skips `testsuite` and `.py` targets, and emits either grouped console diagnostics or an `errors.err` quickfix file.
- Risks: regex heuristics can false-positive or miss constructs; the script intentionally skips Python and testsuite files; `SentenceDotEndCheck`’s regex is broad and can match many comment endings; dependency loading exits the process directly.
- Study notes: the checker is diff-based, not source-tree-based, so it enforces review-time formatting. The `if __name__ == '__main__': unittest.main()` path means direct execution without going through `check_GNU_style.py` runs unit tests rather than patch checking.

## `sources/binutils-gdb/contrib/dg-extract-results.py`
- Purpose: merge DejaGnu `.sum` or `.log` outputs from parallelized test runs into a normalized combined report.
- Important symbols/configuration: model classes `ToolRun`, `VariationRun`, `HarnessRun`, `Segment`; controller `Prog`; globals `strict` and `sort_logs`; regexes for test-run headers, tool markers, result lines, and completion lines. `count_names` defines the recognized summary counters.
- Dependencies: only Python stdlib (`getopt`, `re`, `io`, `datetime`, `operator`); uses `safe_open` with `surrogateescape` to tolerate binary junk in logs.
- Integration role: reconstructs logical DejaGnu structure as tool -> variation -> harness -> segment/result, preserves or reorders chunks for `.log` mode, recomputes summary counts, and handles special `acats` formatting separately.
- Risks: parser is line-format-sensitive; unknown summary lines are fatal; ordering depends on heuristics like “first result key” and the gfortran-specific `gfortran.dg/g77/` hack; timeout warnings are rewritten into synthetic result lines.
- Study notes: this is a structured reimplementation of the shell script below. The distinction between segment replay for logs and sorted result replay for sums is the key architectural idea.

## `sources/binutils-gdb/contrib/dg-extract-results.sh`
- Purpose: older shell/AWK implementation of DejaGnu result extraction/merging, with a preference to exec the Python rewrite when available.
- Important symbols/configuration: `MODE=sum|log`, `TOOL`, `VARIANTS`, secure temp dir creation, `GREP` capability check for `--text`, and generated AWK programs (`acats.awk`, `variants.awk`, `guts.awk`, `sums.awk`, `total.awk`).
- Dependencies: shell environment plus `python3/python/python2`, `awk`, `grep`, `sort`, `head`, `tail`, `mktemp`, `sed`, `cat`, `expr`.
- Integration role: compatibility layer for environments that still invoke the historic script name. If Python is unavailable, it performs the full merge pipeline itself using temp files and AWK reducers.
- Risks: mutates input files when `grep --text` is unavailable by rewriting them through `cat -v`; heavy reliance on tool-specific text layout and shell quoting; more fragile and harder to maintain than the Python version.
- Study notes: compare with `dg-extract-results.py` to understand intent versus legacy implementation details. The shell version makes the merge algorithm explicit through its temporary per-`*.exp` lists and counter-aggregation passes.

## `sources/binutils-gdb/contrib/mklog.py`
- Purpose: generate ChangeLog skeleton entries from unified diffs, optionally appending them into an existing git commit message and optionally expanding PR titles from GCC Bugzilla.
- Important symbols/configuration: regexes for PR/DR extraction and function-like constructs, `function_extensions`, `find_changelog`, `extract_function_name`, `generate_changelog`, and `--no-functions`, `--fill-up-bug-titles`, `--changelog` CLI options.
- Dependencies: `requests` for Bugzilla REST access and `unidiff.PatchSet` for diff parsing; stdlib `argparse`, `os`, `re`, `sys`, `itertools.takewhile`.
- Integration role: maps each changed file to the nearest ancestor `ChangeLog`, groups entries by that directory, infers changed functions/macros/types from hunks, and formats GNU-style ChangeLog bullets.
- Risks: function detection is heuristic and C/C++-centric; network access for PR titles is unconditional when enabled and lacks retry/error handling; `get_pr_titles` prints intermediate output, which looks accidental for a library-style helper.
- Study notes: the logic is diff-driven rather than AST-driven. `find_changelog` anchored at `gcc_root` explains why path layout matters for correct grouping.

## `sources/binutils-gdb/cpu/simplify.inc`
- Purpose: Scheme-like macro convenience layer for GNU Binutils `.cpu` architecture description files.
- Important symbols/configuration: wrapper `define-pmacro` forms such as `define-normal-enum`, `define-normal-ifield`, `define-normal-hardware`, `define-normal-operand`, `define-normal-insn`, plus shorthand aliases like `dnf`, `dnh`, `dno`, `dni`, `dnmi`.
- Dependencies: assumes a surrounding macro system that already provides primitives like `define-full-enum`, `define-full-ifield`, `define-full-hardware`, `define-derived-operand`, and related `.cpu` processing infrastructure.
- Integration role: reduces verbosity and standardizes common declarations in CPU description sources, which feed assembler/disassembler/simulator generation.
- Risks: purely positional wrapper APIs make misuse easy; shorthand forms can obscure which defaults are being applied; comments note deprecated aliases still in wide use.
- Study notes: this file is best read as a DSL adapter. Track which “full” primitive each macro expands to and what defaults it injects, especially mode/default handler behavior.

## `sources/binutils-gdb/djunpack.bat`
- Purpose: DOS batch helper for unpacking a GDB release tarball while renaming files that conflict with DOS filename restrictions.
- Important symbols/configuration: hardcoded `GDBVER=gdb-5.0`, use of `djtar` with `fnchange.lst`, `sed` substitution of `@V@`, and a `command.com /e:4096` re-exec path for larger environment space.
- Dependencies: DOS shell, `djtar`, `sed`, and CRLF line endings. It expects the archive to contain `%GDBVER%/gdb/config/djgpp/fnchange.lst`.
- Integration role: distribution-era compatibility tooling for DJGPP/DOS users, translating the upstream archive into a DOS-friendly extracted tree.
- Risks: version string must be manually updated per release; failure detection is primitive; assumes backslash path syntax and DOS copy behavior around empty files.
- Study notes: this is legacy packaging glue, not build logic. The rename list in `fnchange.lst` is the important external control point.

## `sources/binutils-gdb/elfcpp/aarch64.h`
- Purpose: ABI constants header for AArch64 ELF relocation codes within `elfcpp`.
- Important symbols/configuration: enum values `R_AARCH64_*` covering static relocations, TLS relocations, and dynamic relocations like `R_AARCH64_GLOB_DAT`, `R_AARCH64_RELATIVE`, `R_AARCH64_TLSDESC`.
- Dependencies: none beyond inclusion in C++ code that uses `namespace elfcpp`; comments reference the ARM AArch64 ELF ABI document and note a deliberate divergence for `TLS_DTPMOD64`/`TLS_DTPREL64` numbering.
- Integration role: shared numeric source of truth for linkers/loaders/object readers that need to interpret or emit AArch64 relocation records.
- Risks: ABI headers are compatibility-critical; the documented spec-vs-implementation mismatch for TLS relocations is easy to mishandle if another component trusts the spec instead of binutils practice.
- Study notes: focus on relocation families and the comment formulas (`S`, `A`, `P`, GOT/TLS terms). Those formulas explain linker semantics even though this file contains only constants.

## `sources/binutils-gdb/elfcpp/arm.h`
- Purpose: ABI constants header for 32-bit ARM ELF relocation codes, ARM `e_flags`, and ARM EABI attribute/tag values.
- Important symbols/configuration: large `R_ARM_*` relocation enum; `EF_ARM_*` flags with helper `arm_eabi_version`; EABI float ABI flags; CPU architecture tags (`TAG_CPU_ARCH_*`); object attribute tags (`Tag_*`); attribute value enums like `AEABI_VFP_args_*`; `EXIDX_CANTUNWIND`.
- Dependencies: none beyond consumers in `elfcpp`/linker code; comments cite ARM ELF and EABI specs.
- Integration role: central metadata contract for ARM ELF parsing and emission, spanning relocations, object compatibility flags, exception index semantics, and build attributes used in ABI compatibility checks.
- Risks: heterogeneous enum content in one header means consumers must know which namespace subset they are using; some entries are deprecated/obsolete/private/reserved, so code must distinguish accepted legacy values from active ABI values.
- Study notes: this file is broader than `aarch64.h`: not just relocations but also compatibility metadata. The inline `arm_eabi_version` helper is the only executable logic.

## `sources/binutils-gdb/elfcpp/dwarf.h`
- Purpose: DWARF constant definitions for `elfcpp`, including generated enums from `dwarf2.def` and hand-written enums for EH encoding, line tables, languages, range lists, and package-section IDs.
- Important symbols/configuration: macro-generated enums `DW_TAG`, `DW_FORM`, `DW_AT`, `DW_OP`, `DW_ENCODING`, `DW_CFA`, `dwarf_name_index_attribute`, `dwarf_unit_type`; additional enums `DW_EH_PE`, `DW_LNCT`, `DW_LINE_OPS`, `DW_LINE_EXTENDED_OPS`, `DW_LANG`, `DW_RLE`, `DW_SECT`.
- Dependencies: local include `dwarf2.def`; otherwise standalone C++ header content in `namespace elfcpp`.
- Integration role: canonical numeric vocabulary for DWARF producers/consumers in the tree, especially linkers and ELF tooling that must preserve or interpret debug/unwind metadata without depending on external DWARF libraries.
- Risks: macro-based enum generation hides the final symbol set unless `dwarf2.def` is also inspected; ABI stability matters because these numeric codes are serialized into object files and debug sections.
- Study notes: separate “generated core DWARF codes” from “manually maintained extension enums.” `DW_LANG` shows active DWARF evolution, while `DW_SECT` captures split DWARF/Fission packaging concerns.
