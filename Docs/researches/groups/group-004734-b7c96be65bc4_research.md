## `sources/libabigail/relicensing-scripts/do-relicensing.sh`
- Purpose: driver for relicensing work. It reads `relicensing-scripts/files-with-lgplv3.txt`, filters lines starting with `.`, and prints `replace-spdx-license.sh` commands to migrate `LGPL-3.0-or-later` to `Apache-2.0 WITH LLVM-exception`.
- Important behavior: it only `echo`es commands; it does not execute them. The input list is expected to contain relative paths rooted at `.`.
- Dependencies/integration: depends on `grep`, shell `while read`, and the sibling script `relicensing-scripts/replace-spdx-license.sh`.
- Risks/study notes: hard-coded relative paths mean it is sensitive to current working directory. Because it emits commands instead of running them, a caller must explicitly pipe/eval the output. `read file` and later quoting are adequate for output generation, but input parsing still depends on newline-delimited paths.

## `sources/libabigail/relicensing-scripts/has-spdx-header.sh`
- Purpose: detect an SPDX license identifier near the top of a file and emit either the license string or a “no license” result.
- Important symbols/options: `display_usage`, `emit_output_no_license`, `emit_output_with_license`, `main`; flags `-f|--file`, `-q|--quiet`, `--show-no-spdx`. `main` inspects only the first 5 lines via `head --lines=5` and extracts with `sed -E`.
- Dependencies/integration: GNU-style `head` option syntax and `sed -E`; useful as a helper for repository-wide license auditing scripts.
- Risks/study notes: `$file` is unquoted in `head`, so whitespace or glob characters in paths are unsafe. Only the first 5 lines are scanned. `--show-no-spdx` oddly checks for a second argument and reuses it as `display_file_name`, so callers need to match this custom CLI shape exactly.

## `sources/libabigail/relicensing-scripts/replace-spdx-license.sh`
- Purpose: in-place SPDX header rewrite helper. It changes a file only if the current extracted SPDX id exactly matches `--from`.
- Important symbols/options: `from_license_id`, `to_license_id`, `input_file`, `main`; accepted flags are `-f|--from` and `-t|--to`. It reads the first 5 lines, extracts `SPDX-License-Identifier`, then runs `sed -i -r "s/$from_license_id/$to_license_id/"`.
- Dependencies/integration: GNU `head`, GNU `sed -r/-i`; intended to be called by `do-relicensing.sh`.
- Risks/study notes: `$input_file` is unquoted in multiple places. The sed replacement is not escaped, so regex metacharacters in license ids are interpreted literally by sed’s regex engine. Replacement is not restricted to the SPDX line, so the first matching text anywhere in the file could be rewritten.

## `sources/libabigail/scripts/dot_to_png.sh`
- Purpose: batch-convert `*.gv` Graphviz files in the current directory to PNG.
- Important behavior: loops over `*.gv`, computes `outputpng=${i//gv/png}`, and invokes `dot -v -Tpng:cairo -o "$outputpng" "$i"`.
- Dependencies/integration: requires Bash and Graphviz `dot` with Cairo PNG output support. This is a standalone developer utility script.
- Risks/study notes: `${i//gv/png}` replaces every `gv` substring, not just a final extension, so names containing `gv` elsewhere can be mangled. The script assumes the shell expands `*.gv`; with no matches, Bash may pass the literal pattern unless `nullglob` is set.

## `sources/libabigail/scripts/dot_to_svg.sh`
- Purpose: batch-convert `*.gv` Graphviz files to SVG.
- Important behavior: identical structure to `dot_to_png.sh`, but uses `-Tsvg:cairo` and `${i//gv/svg}`.
- Dependencies/integration: Bash plus Graphviz `dot`.
- Risks/study notes: same filename-rewrite caveat as the PNG variant: all `gv` substrings are replaced, not only the suffix. It is directory-local and has no input validation.

## `sources/libabigail/scripts/make-verbose.sh`
- Purpose: tiny convenience wrapper to run verbose builds with `make V=1`.
- Important configuration: no shebang; just a single `make V=1` invocation.
- Dependencies/integration: depends on being executed in a shell-compatible context from a build directory where `make` is meaningful.
- Risks/study notes: because there is no shebang, direct execution relies on the caller’s shell or file association. It hardcodes the Automake-style `V=1` verbosity convention.

## `sources/libabigail/scripts/svg_to_plain_svg.sh`
- Purpose: batch-convert SVG files to “plain SVG” via Inkscape export.
- Important behavior: loops over `*.svg` and runs `inkscape "$i" --export-plain-svg="${i//svg/plain.svg}"`.
- Dependencies/integration: Bash and Inkscape CLI.
- Risks/study notes: `${i//svg/plain.svg}` rewrites every `svg` substring, not only the extension. CLI flags reflect an older Inkscape interface, so portability depends on installed Inkscape version.

## `sources/libabigail/scripts/svg_to_png_and_pdf.sh`
- Purpose: batch-export each SVG to both PNG and PDF.
- Important behavior: for each `*.svg`, invokes `inkscape "$i" --export-png="${i//svg/png}" --export-pdf="${i//svg/pdf}"`.
- Dependencies/integration: Bash and Inkscape CLI; a developer utility for asset conversion.
- Risks/study notes: same broad substring replacement issue as the other conversion scripts. Uses legacy `--export-png/--export-pdf` flags, which may not match newer Inkscape CLI conventions.

## `sources/libabigail/src/Makefile.am`
- Purpose: Automake manifest for building the `libabigail.la` shared library and defining its compile/link settings.
- Important configuration: `lib_LTLIBRARIES=libabigail.la`; `VIZ_SOURCES` groups visualization sources; `libabigail_la_SOURCES` enumerates the core IR/comparison/reader/writer sources; optional `abg-ctf-reader.cc` and `abg-btf-reader.cc` are included behind `CTF_READER` and `BTF_READER`.
- Dependencies/integration: links with `$(DEPS_LIBS)` plus explicit `-lpthread`; uses `-Wl,--as-needed -no-undefined -version-info $(LIBABIGAIL_SO_CURRENT):...`; `AM_CPPFLAGS` injects `ABIGAIL_ROOT_SYSTEM_LIBDIR`, dependency flags, warnings, and source/build include roots.
- Risks/study notes: tightly coupled to Autotools/libtool conventions and GNU-ish linker behavior. Feature macros in the build must stay consistent with conditional source inclusion; otherwise declarations and implementations can diverge.

## `sources/libabigail/src/abg-btf-reader.cc`
- Purpose: optional BTF front-end (`#ifdef WITH_BTF`) that reads BTF debug info from ELF files and constructs libabigail IR/corpus objects, with special handling for Linux kernel `vmlinux` plus split-module BTF.
- Important symbols/configuration: `btf_offset_to_string`; `btf_type_to_abi_artifact_map_type`; class `abigail::btf::reader : public elf_based_reader`; state fields `base_btf_handle_`, `split_btf_handle_`, `cur_tu_`, `types_to_canonicalize_`, `btf_type_to_artifacts_`. Main flow is `read_corpus()` -> `read_debug_info_into_corpus()` -> `build_ir_node_from_btf_type()`, with per-kind builders such as `build_int_type`, `build_enum_type`, `build_class_or_union_type`, `build_function_decl`, `build_variable_decl`. Feature gating depends on `WITH_BTF`, `WITH_BTF__GET_NR_TYPES` / `WITH_BTF__TYPE_CNT`, `WITH_BTF_ENUM64`, `WITH_BTF_KIND_TYPE_TAG`, `WITH_BTF_KIND_DECL_TAG`.
- Dependencies/integration: depends on libbpf `<bpf/btf.h>`, ELF helpers, IR internals, and corpus/origin machinery. It marks the corpus with `corpus::BTF_ORIGIN`, builds one artificial translation unit for all BTF-emitted artifacts, and uses ELF symbol export checks to decide whether to materialize functions/variables unless `load_all_types` is enabled.
- Risks/study notes: resource management is manual around raw `::btf*` handles; split BTF handles are intentionally retained until the whole kernel corpus group is finished because type memory lives in those handles. Some semantic fidelity is approximate: locations are mostly empty, many alignments are `0`, the artificial TU is hardcoded with 64-bit address size, and several BTF kinds (`DATASEC`, type/decl tags) are ignored. The artifact map caches by `const btf_type*`, so correctness depends on handle lifetime. The builder also immediately scopes/canonicalizes many synthesized types, so this file is central to BTF-to-IR identity behavior.

## `sources/libabigail/src/abg-comp-filter.cc`
- Purpose: implements diff-tree filtering/categorization logic for ABI comparisons, separating “harmless” changes from “harmful” ones and tagging diff nodes with `diff_category` bits.
- Important symbols: overloaded `apply_filter`; many local predicates such as `type_size_changed_with_impact`, `has_offset_changes`, `class_diff_has_only_harmless_changes`, `has_harmful_enum_change`, `has_void_ptr_to_ptr_change`, `type_diff_has_typedef_cv_qual_change_only`; core categorization functions `categorize_harmless_diff_node`, `categorize_harmful_diff_node`, and visitor `harmless_harmful_filter::visit/visit_end`.
- Dependencies/integration: relies on the comparison diff hierarchy, IR helpers, symbol metadata, and canonical-diff traversal semantics. Integration-wise, this is the policy layer that annotates diff nodes before reporting/stat collection, including propagation to canonical diff nodes.
- Risks/study notes: behavior is heuristic-heavy and encodes ABI policy choices, not just structural comparison. Many cases are intentionally special-cased: decl-only types, anonymous members/types, enum-to-int compatibility, fake-vs-real flexible array members, benign unknown-size arrays, cv-only changes, virtual offset changes. Because categories are accumulated during traversal and mirrored onto canonical nodes, subtle changes here can affect filtering, diagnostics, and statistics across the whole comparison pipeline.

## `sources/libabigail/src/abg-comparison-priv.h`
- Purpose: internal private header for the comparison subsystem. It defines pimpl layouts, hashing/equality helpers, sorting/comparison functors, and private utility declarations used across libabigail internals but not intended for public clients.
- Important symbols/configuration: `types_or_decls_hash/equal`, `diff_hash/equal`, `diff_context::priv`, `diff::priv`, and many per-diff `priv` structs (`var_diff::priv`, `class_or_union_diff::priv`, `function_type_diff::priv`, `corpus_diff::priv`, etc.). `diff_context::priv` carries reporting/filtering/suppression flags; `diff::priv::is_filtered_out` centralizes category-based suppression logic.
- Dependencies/integration: includes `abg-hash.h`, `abg-suppression.h`, `abg-comparison.h`, `abg-comp-filter.h`, `abg-sptr-utils.h`, `abg-tools-utils.h`. It is the shared internal state model behind diff creation, canonicalization, lookup-table caching, suppression application, reporting order, and statistics emission.
- Risks/study notes: equality and hashing of diffs are pointer-identity based through `canonical_diff`, so lifecycle/invariant bugs can corrupt set/map behavior. The header exposes many mutable caches and counters across translation units, which makes ordering and invalidation rules important. If new `diff_category` bits or new diff subtypes are added, both the pimpl state and `is_filtered_out`/sort helper ecosystem need coordinated updates.
