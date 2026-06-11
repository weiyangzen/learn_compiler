## `sources/binutils-gdb/ltoptions.m4`
- Purpose: Libtool/Autoconf option plumbing. It normalizes option names, records whether options were seen, dispatches option-specific handlers, and installs defaults for `LT_INIT`/`LTDL_INIT`.
- Important symbols: `_LT_MANGLE_OPTION`, `_LT_SET_OPTION`, `_LT_IF_OPTION`, `_LT_UNLESS_OPTIONS`, `_LT_SET_OPTIONS`, `_LT_MANGLE_DEFUN`, `LT_OPTION_DEFINE`; concrete handlers for `dlopen`, `win32-dll`, `shared`, `static`, `fast-install`, `pic-only`, `no-pic`, plus `LTDL_INIT` mode/type selectors.
- Dependencies/integration: built on M4 and Autoconf primitives such as `AC_DEFUN`, `AU_DEFUN`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_CHECK_TOOL`, `AS_HELP_STRING`, and `_LT_DECL`. This is part of the libtool macro layer consumed while generating `configure`.
- Risks/study notes: unknown options only raise `m4_warning`; behavior depends on default handlers running when neither side of an option pair is set; legacy `AU_DEFUN` wrappers keep obsolete entry points alive, so behavior is split between modern `LT_INIT(...)` style and compatibility shims.

## `sources/binutils-gdb/ltsugar.m4`
- Purpose: compatibility “sugar” layer for older Autoconf/M4 versions, providing list, string, append, combine, and dictionary-like helpers that libtool macros can rely on consistently.
- Important symbols: `lt_join`, `lt_car`, `lt_cdr`, `lt_append`, `lt_combine`, `lt_if_append_uniq`, `lt_dict_add`, `lt_dict_add_subkey`, `lt_dict_fetch`, `lt_if_dict_fetch`, `lt_dict_filter`.
- Dependencies/integration: pure M4; no shell logic here. Other libtool `.m4` files use these helpers to avoid version-specific quoting and expansion bugs in older `m4sugar`.
- Risks/study notes: the file exists mainly because historical Autoconf versions had broken built-ins; quoting behavior is subtle, so downstream macro bugs often trace back to expansion order rather than shell logic.

## `sources/binutils-gdb/ltversion.m4`
- Purpose: publishes libtool macro version metadata into the Autoconf environment.
- Important symbols: `LT_PACKAGE_VERSION`, `LT_PACKAGE_REVISION`, and `LTVERSION_VERSION`, which sets `macro_version`/`macro_revision` and exposes them via `_LT_DECL`.
- Dependencies/integration: depends on `_LT_DECL` from the wider libtool macro set; consumed during `configure` generation so builds can record which libtool macro release was used.
- Risks/study notes: marked “Generated from `ltversion.in`”, so manual edits are likely ephemeral; version drift between generated macros and the rest of the libtool stack would be a configuration-time consistency issue.

## `sources/binutils-gdb/lt~obsolete.m4`
- Purpose: aclocal compatibility shim. It reintroduces many old `AC_DEFUN` names as no-op placeholders so aclocal does not incorrectly pull in system libtool macros during bootstrap.
- Important symbols: `LTOBSOLETE_VERSION` and a long list of `m4_ifndef([NAME], [AC_DEFUN([NAME])])` stubs for withdrawn/relocated libtool macros.
- Dependencies/integration: intended for macro discovery rather than runtime logic; it complements the local libtool macro set so bootstrap tools prefer repository-local definitions.
- Risks/study notes: this file intentionally preserves historical names indefinitely for older aclocal compatibility; the risk is maintenance burden and stale compatibility surface, not runtime behavior.

## `sources/binutils-gdb/multilib.am`
- Purpose: shared Automake fragment for multilib recursion targets.
- Important symbols/configuration: default variables `MULTISRCTOP`, `MULTIBUILDTOP`, `MULTIDIRS`, `MULTISUBDIR`, `MULTIDO`, `MULTICLEAN`; targets `all-multi`, `install-multi`, `mostlyclean-multi`, `clean-multi`, `distclean-multi`, `maintainer-clean-multi`.
- Dependencies/integration: relies on callers defining `MULTIDO`/`MULTICLEAN` command wrappers; hooks multilib behavior into Automake’s `*-local` targets and preserves GNU Make jobserver support by keeping an explicit `$(MAKE)` token in comments.
- Risks/study notes: if the embedding makefile does not provide meaningful `MULTIDO`/`MULTICLEAN`, these targets degrade to `true`; this is build-graph glue, not a standalone build script.

## `sources/binutils-gdb/opcodes/MAINTAINERS`
- Purpose: redirect only; it tells readers to use `../binutils/MAINTAINERS`.
- Dependencies/integration: documentation-level linkage to the parent tree’s maintainer file.
- Risks/study notes: no build or code behavior here; the only maintenance risk is the indirection becoming stale if the referenced file moves.

## `sources/binutils-gdb/opcodes/Makefile.am`
- Purpose: primary Automake source for building `libopcodes`, its install/noinstall variants, message catalog inputs, and many generated opcode/decoder sources.
- Important symbols/configuration: `SUBDIRS = . po`; `libopcodes.la`/`libopcodes.a`; architecture source inventories in `TARGET32_LIBOPCODES_CFILES`, `TARGET64_LIBOPCODES_CFILES`, `LIBOPCODES_CFILES`; conditional `INSTALL_LIBBFD`; generated-source rules for CGEN CPUs, AArch64 (`aarch64-gen`), i386 (`i386-gen`), IA-64 (`ia64-gen`), `opc2c`, `s390-mkopc`, and `z8kgen`; `MIPS_DEFS` and `@archdefs@` per-target compile tweaks.
- Dependencies/integration: heavily tied to `../bfd`, `../include`, `../cpu`, libtool, Automake, and optional maintainer tooling (`guile`, CGEN scripts, generated tables). `@...@` substitutions connect it to `configure`.
- Risks: visible build fragility includes the typo `$(srcdir)lm32-desc.h` (missing slash) in the LM32 generated-source prerequisite list, and `opc2c$(EXEEXT_FOR_BUILD): opc2c.o $(BUILD_LIBS_DEPS)` referencing `BUILD_LIBS_DEPS` while the file earlier defines `BUILD_LIB_DEPS`; both look like easy-to-miss build issues. The `stamp-lib` rule is explicitly a compatibility hack to copy `.libs/libopcodes.a` into the build dir.
- Study notes: this file is the best map of libopcodes architecture coverage and code-generation pathways; start with `libopcodes_la_*`, then the generator rules, then the maintainer-only CGEN section.

## `sources/binutils-gdb/opcodes/Makefile.in`
- Purpose: generated Automake output corresponding to `Makefile.am`, with configure substitutions expanded into actual build/install rules.
- Important symbols/configuration: concrete `@...@` substitution sites for toolchain/config values; recursive build/install/clean targets; compiled dependency includes for virtually every opcode object; preserved generator rules and install conditionals for `libopcodes`.
- Dependencies/integration: depends on `configure`, `config.status`, `aclocal.m4`, libtool, Automake helpers, and all substituted variables from the top-level configuration step.
- Risks: as generated output, manual edits are not durable; the same visible source-level issues propagate here, including the `$(srcdir)lm32-desc.h` typo and the `BUILD_LIBS_DEPS` reference on `opc2c`. Its size also means debugging often requires tracing back to `Makefile.am` rather than patching here.
- Study notes: useful for seeing the exact post-configuration build graph and install behavior, but it is derivative; authoritative intent lives in `Makefile.am` plus `configure.ac`.

## `sources/binutils-gdb/opcodes/aarch64-asm-2.c`
- Purpose: generated switch-table layer for AArch64 assembler encoding. It canonicalizes alias opcodes to “real” opcode table entries and dispatches operand kinds to concrete inserter functions.
- Important symbols: `aarch64_find_real_opcode` maps alias enum IDs to canonical opcode enum IDs; `aarch64_insert_operand` switches on `enum aarch64_opnd` and routes each operand kind to functions like `aarch64_ins_regno`, `aarch64_ins_limm`, `aarch64_ins_sve_addr_*`, `aarch64_ins_sme_*`, etc.
- Dependencies/integration: depends on `aarch64_opcode_table`, `aarch64_operands`, generated enum constants from `aarch64-tbl-2.h`, and the handwritten inserter implementations declared in `aarch64-asm.h` and defined in `aarch64-asm.c`.
- Risks/study notes: this is generated by `aarch64-gen`, so it must stay synchronized with the handwritten encoder helpers. Unknown alias keys return `NULL`, while an unhandled operand kind hits `assert (0); abort ()`, so coverage gaps become hard failures rather than soft diagnostics.

## `sources/binutils-gdb/opcodes/aarch64-asm.c`
- Purpose: core handwritten AArch64 encoding engine for `libopcodes`. It turns a validated `aarch64_inst` into a machine instruction word, handling field packing, operand-specific encodings, alias rewrites, special flag-driven encodings, qualifier-variant encodings, and verifier calls.
- Important symbols: utility packers `insert_fields`, `insert_all_fields*`; a large family of `aarch64_ins_*` operand inserters for GPR/FPR/SIMD/SVE/SME/system/address/immediate forms; alias converters like `convert_lsl_to_ubfm`, `convert_mov_to_movewide`, `convert_cset_to_csinc`; encoding passes `do_special_encoding`, `aarch64_encode_variant_using_iclass`, and the top-level `aarch64_opcode_encode`.
- Dependencies/integration: relies on types/tables/helpers from `aarch64-opc.h` and related code: `insert_field`, `extract_field`, `aarch64_fields`, qualifier utilities, operand metadata, verifier callbacks, constraint matchers, and translated diagnostics via `opintl.h`. It works together with generated dispatch in `aarch64-asm-2.c`.
- Risks: correctness is distributed across constraint checking, alias conversion, per-operand inserters, special flag encoders, iclass-specific variant encoding, and verifier passes. Many paths assume prior validation and use `assert`/`abort`, so malformed internal state is fatal. The function also mutates a copy of the instruction during alias lowering, which is safe here but important for debugging.
- Study notes: read `aarch64_opcode_encode` first to understand the pipeline, then `aarch64_find_real_opcode`/alias conversion, then `do_special_encoding`, then individual inserters for the operand family you care about. SVE/SME handling is present directly here, not isolated elsewhere.

## `sources/binutils-gdb/opcodes/aarch64-asm.h`
- Purpose: interface header shared by the handwritten encoder and the generated dispatcher.
- Important symbols: declarations for `aarch64_find_real_opcode`, `aarch64_insert_operand`, and the full set of `aarch64_ins_*` operand inserters via `AARCH64_DECL_OPD_INSERTER`.
- Dependencies/integration: includes `aarch64-opc.h`; consumed by both `aarch64-asm.c` and `aarch64-asm-2.c` so the generated switch layer can call handwritten helpers with a stable signature.
- Risks/study notes: declaration drift would break the generated/manual split immediately; this header is effectively the contract boundary between generated opcode tables and handwritten encoding logic.
