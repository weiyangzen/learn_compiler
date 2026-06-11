## `sources/bpf-next/scripts/checkstack.pl`
- Purpose: parses `objdump -d` text from stdin and reports functions whose inferred stack usage exceeds `min_stack` (default `512`), sorted by descending size.
- Important symbols/config: arch-specific regexes in `$re` and `$dre`; `$funcre` detects function labels; optional `$sub` hook handles special cases like ARM `push`; `@stack` collects formatted output lines.
- Dependencies/integration: depends on objdump output shape and architecture naming; meant for kernel images/modules (`vmlinux`, `.ko`) and uses `file format` lines to label module origin.
- Risks: all stack accounting is heuristic and regex-driven, so compiler output changes or unhandled prologue forms can undercount/overcount; dynamic stack adjustments are only partially modeled; unknown arch exits immediately.
- Study notes: `arm_push_handling()` counts register-list pushes when frame pointers are enabled; signed/hex fixups around large values are compensating for encoded negative immediates.

## `sources/bpf-next/scripts/checksyscalls.sh`
- Purpose: checks whether the current architecture exposes the expected syscall set relative to `arch/x86/entry/syscalls/syscall_32.tbl`, excluding known legacy or intentionally absent calls.
- Important symbols/config: `reference_table` points to the i386 syscall table; `ignore_list()` emits a generated C header full of `__IGNORE_*` macros conditioned on config/macros like `CONFIG_MMU`, `BITS_PER_LONG`, `__ARCH_WANT_*`; `syscall_list()` emits `#warning` probes for missing `__NR_*`.
- Dependencies/integration: pipes generated C into the provided compiler command (`$* -E -x c -`), so it relies on asm headers and the target compiler/preprocessor setup; appends dependency info to `DEPFILE` for fixdep.
- Risks: correctness depends on preprocessing environment matching the target arch/config; reference baseline is intentionally x86-32-centric, so ignore maintenance is critical to avoid false positives.
- Study notes: this is a compile-time compatibility probe, not a runtime syscall tester.

## `sources/bpf-next/scripts/checkversion.pl`
- Purpose: scans source files for version macros from `<linux/version.h>` and reports missing includes or unnecessary includes.
- Important symbols/config: tracks `fInComment`, `fInString`, `fUseVersion`, and `iLinuxVersion`; recognizes both `#include "linux/version.h"` and `#include <linux/version.h>`.
- Dependencies/integration: pure text scanner over filenames from `@ARGV`; skips generated/UAPI version headers explicitly.
- Risks: comment/string stripping is simple stateful parsing and may mis-handle unusual preprocessor constructs; it only looks for a fixed set of version macros.
- Study notes: emits “need linux/version.h” when macros are used without the include, and “not needed” when the include exists but usage was not found.

## `sources/bpf-next/scripts/clang-tools/gen_compile_commands.py`
- Purpose: generates `compile_commands.json` for kernel builds by parsing `.cmd` files instead of instrumenting the build directly.
- Important symbols/config: `_LINE_PATTERN` extracts `command_prefix` and source `file_path`; `_EXCLUDE_DIRS` prunes nonstandard or irrelevant trees; supports directory walks, archive members via `llvm-ar -t`, and `modules.order`.
- Dependencies/integration: depends on kernel `.cmd` file format, archive listing output, and existing built objects; outputs JSON entries with `directory`, canonical `file`, and `command`.
- Risks: only reads the first line of each `.cmd`; unsupported `.cmd` format changes or missing referenced source files are skipped with `INFO`; `tools/` is intentionally excluded due to different build metadata.
- Study notes: `process_line()` converts `$(pound)` back to `#`, because `.cmd` content is Make-escaped.

## `sources/bpf-next/scripts/clang-tools/run-clang-tools.py`
- Purpose: runs `clang-tidy` or clang static analyzer over a compilation database in parallel.
- Important symbols/config: CLI `type` selects default check sets; `-checks` overrides them; `-header-filter` is forwarded; multiprocessing pool uses `run_analysis()` per compile entry.
- Dependencies/integration: consumes `compile_commands.json`; shells out to `clang-tidy` with `-p <db>` and uses each entry’s `directory` as cwd.
- Risks: script references `os` inside `BrokenPipeError` handling but never imports it, so that path is broken; `type == "clang-analyzer"` still invokes `clang-tidy` with analyzer checks rather than a distinct analyzer binary; output ordering is nondeterministic under parallelism.
- Study notes: skips non-`.c`/`.cpp` inputs explicitly, which matters because kernel compile databases may include assembly.

## `sources/bpf-next/scripts/crypto/gen-fips-testvecs.py`
- Purpose: emits C definitions for fixed FIPS self-test vectors, intended to generate `lib/crypto/fips.h`.
- Important symbols/config: hardcoded `fips_test_data` and `fips_test_key`; `print_static_u8_array_definition()` formats `static const u8 ...[] __initconst __maybe_unused`; produces HMAC-SHA1/256/512, SHA3-256, and AES-CMAC digests.
- Dependencies/integration: requires `python-cryptography` plus Python stdlib `hashlib`/`hmac`; generated output includes `<linux/fips.h>`.
- Risks: generation depends on external Python crypto package availability and behavior; hardcoded vectors mean any consumer ABI/name changes require generator updates.
- Study notes: the key is 16 bytes, so AES-CMAC here is AES-128 despite the generic naming.

## `sources/bpf-next/scripts/crypto/gen-hash-testvecs.py`
- Purpose: generates broad hash/MAC test vectors, including special consolidated stress vectors, for multiple algorithms.
- Important symbols/config: `DATA_LENS` selects representative sizes; `rand_bytes()` is a deterministic LCG shared conceptually with kernel-side tests; local reference implementations exist for `AesCmac`, `Poly1305`, `Ghash`, `Polyval`, and `nh()`.
- Dependencies/integration: uses `hashlib`, `hmac`, `sys`, and `python-cryptography`; output format is C source snippets containing arrays/struct initializers keyed by algorithm-specific constants.
- Risks: custom reference implementations are intentionally simple, so bugs here would poison generated vectors; `print_static_u8_array_definition()` emits `static const u8 {name} = {` without `[]`, relying on callers embedding array declarators in `name`.
- Study notes: algorithm dispatch at file end defines the generated corpus; `sha3` is special-cased to emit SHA3-256 plus SHAKE-derived consolidated vectors, and `sm3` skips HMAC because kernel support is absent.

## `sources/bpf-next/scripts/decode_stacktrace.sh`
- Purpose: post-processes kernel stack traces into symbol/file/line information, including module and debuginfod support.
- Important symbols/config: tool prefix/suffix logic honors `LLVM` and `CROSS_COMPILE`; `find_module()`, `parse_symbol()`, and `handle_line()` are the core decoders; `-R` toggles caller-vs-return-address interpretation.
- Dependencies/integration: shells out to `readelf`, `addr2line`, `nm`, `gdb`, optional `debuginfod-find`, and optional Rust demangler (`llvm-cxxfilt`/`c++filt`); consumes raw kernel logs on stdin.
- Risks: parsing is format-sensitive to stack trace text conventions; associative-array caching falls back when shell lacks support; symbol math intentionally subtracts 1 for caller decoding, which is heuristic.
- Study notes: auto base-path detection uses `kernel_init+0x0/0x0`; module lookup prefers debug-info-bearing `.ko` files and warns when only stripped modules are found.

## `sources/bpf-next/scripts/depmod.sh`
- Purpose: wrapper around `depmod` used during `modules_install`.
- Important symbols/config: requires one `KERNELRELEASE`; respects `DEPMOD` override and `INSTALL_MOD_PATH`; builds arguments as `-ae -F "${objtree}/System.map"`.
- Dependencies/integration: expects `objtree` and `System.map` from the kernel build; extends `PATH` with `/sbin` for legacy environments.
- Risks: silently skips depmod when `System.map` is missing or `depmod` is unavailable, which avoids hard failure but can mask incomplete installs.
- Study notes: exits via `exec`, so the wrapper does not continue after launching `depmod`.

## `sources/bpf-next/scripts/dev-needs.sh`
- Purpose: inspects `/sys/devices` probe dependencies for one or more devices using BFS over supplier links and parent hierarchy.
- Important symbols/config: output mode is selected by aliasing `detail` to helpers like `detail_driver`, `detail_module`, `detail_graphviz`, `detail_tsort`; filters include `--allow-no-driver`, `--exclude-devlinks`, `--exclude-parents`.
- Dependencies/integration: must run on the target device with populated sysfs; reads `supplier:*`, `sync_state_only`, `driver`, `module`, `firmware_node`, `of_node`.
- Risks: shell uses arrays, `function`, and `alias`, so it effectively assumes `bash`-like semantics despite `/bin/sh` shebang; heavy reliance on `realpath`, `ls`, and sysfs naming can reduce portability.
- Study notes: `sync_state_only` links are deliberately skipped to avoid proxy dependencies and possible cycles; output dedup is done by sort/uniq rather than during traversal.

## `sources/bpf-next/scripts/dtc/Makefile`
- Purpose: host-build rules for the device tree compiler tools in `scripts/dtc`.
- Important symbols/config: `hostprogs-always-*` builds `dtc` and `fdtoverlay`; `dtc-objs` lists compiler sources plus generated lexer/parser objects; `libfdt-objs` are linked directly into `fdtoverlay` instead of a separate library.
- Dependencies/integration: adds `$(src)/libfdt` include path and defines `NO_YAML`; generated lexer/parser objects get extra include path `-I $(src)`; explicit dependency ensures lexer waits for parser header.
- Risks: `.gitignore` must be kept in sync manually; vendoring libfdt objects directly into a hostprog couples build behavior tightly to this makefile layout.
- Study notes: `NO_YAML` means the in-kernel dtc host build omits YAML output support present upstream.

## `sources/bpf-next/scripts/dtc/checks.c`
- Purpose: validation and fixup engine for dtc’s in-memory device tree, spanning structural, semantic, style, phandle, graph, and bus-specific checks.
- Important symbols/config: `struct check` models a named check with function, severity, status, and prerequisites; macros `WARNING`, `ERROR`, `CHECK` register checks statically; `check_table[]` defines execution universe and option-visible names.
- Dependencies/integration: operates on `struct dt_info`, `struct node`, `struct property` from `dtc.h`; mutates tree state in some passes (`name_properties`, phandle/path fixups, `omit_unused_nodes`, addr/size cell caching).
- Risks: checks are order-dependent and stateful; failed prerequisites mark dependent checks as `PREREQ`; some passes both validate and rewrite data, so reentrancy/reuse of the same tree/check objects is limited.
- Study notes: `parse_checks_option()` toggles severities by name and propagates enable/disable across prerequisite graph; bus-specific logic covers PCI, simple-bus, I2C, SPI, interrupt topology, and graph endpoints.

## `sources/bpf-next/scripts/dtc/data.c`
- Purpose: low-level mutable blob utilities for dtc property payloads, including allocation growth, concatenation, marker tracking, alignment, and typed appends.
- Important symbols/config: `struct data` carries `len`, `val`, and marker list; `data_grow_for()`, `data_merge()`, `data_insert_at_marker()`, and `data_insert_data()` are central mutation helpers; `alloc_marker()` creates offset-tagged annotations.
- Dependencies/integration: used throughout dtc parsing/fixup/output paths; depends on helpers/macros from `dtc.h` such as `cpu_to_fdt*`, `ALIGN`, `xmalloc/xrealloc`, and marker iteration.
- Risks: `data_grow_for()` doubles from `xlen`, not current capacity, so it relies on callers passing structures whose backing allocation is effectively tracked elsewhere; marker offsets must stay synchronized during insert/merge operations.
- Study notes: markers preserve semantic metadata such as phandle references, strings, and labels through blob edits.

## `sources/bpf-next/scripts/dtc/dtc.c`
- Purpose: CLI frontend for dtc, handling format selection, option parsing, validation/fixup pipeline, and final output emission.
- Important symbols/config: global knobs `quiet`, `reservenum`, `minsize`, `padsize`, `alignsize`, `phandle_format`, `generate_symbols`, `generate_fixups`, `auto_label_aliases`, `annotate`; `guess_input_format()` and `guess_type_by_name()` infer formats from path/content.
- Dependencies/integration: dispatches to `dt_from_source/fs/blob`, `process_checks()`, label/fixup generation helpers, sort, then `dt_to_source/yaml/blob/asm`; dependency-file support writes to global `depfile`.
- Risks: many behaviors are mutually constrained (`-p` vs `-S`, `--annotate` only with `-I dts -O dts`); global state means dtc is not structured as a reusable library entrypoint.
- Study notes: plugins (`DTSF_PLUGIN`) automatically enable fixup generation; `fill_fullpaths()` computes `fullpath` and `basenamelen` before checks/output.

## `sources/bpf-next/scripts/dtc/dtc.h`
- Purpose: central API and data-model header for dtc, defining tree/data structures, globals, helper macros, and cross-module function declarations.
- Important symbols/config: `cell_t`, phandle format constants, `struct data`, `struct marker`, `struct property`, `struct node`, `struct reserve_info`, `struct dt_info`; traversal macros `for_each_property`, `for_each_child`, `for_each_label`.
- Dependencies/integration: includes `libfdt_env.h`, `fdt.h`, and local `util.h`; exported prototypes tie together parsing, flattening, checks, fixups, FS import, YAML, and source emission.
- Risks: many modules depend on shared mutable structs directly, so field semantics are part of the implicit ABI inside `scripts/dtc`; globals like `quiet` and `generate_symbols` are cross-cutting.
- Study notes: inline helpers like `phandle_is_valid()`, `dtb_ld*()`, `strends()`, and `ALIGN()` are foundational for parser/output code.

## `sources/bpf-next/scripts/dtc/fdtget.c`
- Purpose: read-only CLI utility for querying DTB node properties, property lists, or subnode lists.
- Important symbols/config: `struct display_info` selects display mode and scalar/string formatting; `show_data()` auto-detects printable strings unless type is forced; `do_fdtget()` iterates node/property argument tuples.
- Dependencies/integration: uses libfdt APIs (`fdt_path_offset`, `fdt_getprop`, property/subnode iterators) plus helpers from `util.h` such as `utilfdt_read()` and `utilfdt_decode_type()`.
- Risks: numeric display guesses default to 4-byte cells when length is divisible by 4, otherwise bytes; subnode listing manually walks tags with a fixed `MAX_LEVEL` 32.
- Study notes: `-d` provides a default output value for missing node/property lookups, which changes failure behavior from hard error to soft output.

## `sources/bpf-next/scripts/dtc/fdtoverlay.c`
- Purpose: CLI wrapper that applies one or more overlay blobs (`.dtbo`) to a base DTB and writes the merged result.
- Important symbols/config: `apply_one()` copies both base and overlay before calling `fdt_overlay_apply()`, growing the temp buffer in `BUF_INCREMENT` chunks on `-FDT_ERR_NOSPACE`; `-i`, `-o`, `-v` control I/O and verbosity.
- Dependencies/integration: uses libfdt overlay APIs and `utilfdt_read/write`; links directly with libfdt objects per makefile.
- Risks: overlay application can intentionally invalidate both blobs on error, so the pre-copy strategy is essential; verbose mode is only informational and does not change error handling.
- Study notes: if application fails and the base lacks `/__symbols__`, it prints a targeted hint to compile the base with `-@`.

## `sources/bpf-next/scripts/dtc/fdtput.c`
- Purpose: mutable CLI utility to write property values or create nodes inside a DTB file.
- Important symbols/config: `enum oper_type` selects property write vs node creation; `encode_value()` packs CLI arguments into binary/string property payloads; `-p` auto-creates missing path components.
- Dependencies/integration: relies on writable libfdt APIs like `fdt_setprop`, `fdt_add_subnode`, `fdt_subnode_offset_namelen`; reads/writes whole blobs via `utilfdt_read/write`.
- Risks: integer encoding only writes 1-byte or 4-byte values despite help mentioning sizes like 2; the code emits an “Out of mmory” typo and uses `sscanf()` without robust range validation.
- Study notes: `create_node()` mutates the provided node path string in place by inserting `'\0'` at the last slash.

## `sources/bpf-next/scripts/dtc/flattree.c`
- Purpose: converts between dtc’s live tree representation and flattened DTB/ASM forms.
- Important symbols/config: `version_table[]` maps DTB version to header size/feature flags; `struct emitter` abstracts binary vs assembly output; `flatten_tree()` serializes nodes/properties, while `unflatten_tree()` reconstructs them from structure/string blocks.
- Dependencies/integration: uses `data_*` utilities, dtc tree structures, `srcfile_relative_open()`, and FDT layout definitions; `dt_to_blob()`, `dt_to_asm()`, and `dt_from_blob()` are key integration points for the dtc CLI.
- Risks: version-specific quirks are substantial: fullpath names, synthetic `name` properties, old alignment rules, and NOP handling all vary; malformed blobs trigger hard `die()` exits.
- Study notes: blob generation honors global padding/reserve options; parsing sets `DTSF_PLUGIN` if `__fixups__` or `__local_fixups__` nodes are present.

## `sources/bpf-next/scripts/dtc/fstree.c`
- Purpose: imports a `/proc/device-tree`-style filesystem directory into dtc’s live tree representation.
- Important symbols/config: `read_fstree()` recurses directories, turning regular files into properties via `data_copy_file()` and subdirectories into child nodes.
- Dependencies/integration: uses POSIX directory/stat APIs and dtc builders like `build_node()`, `build_property()`, `add_child()`, and `name_node()`; `dt_from_fs()` wraps the result in `struct dt_info`.
- Risks: only regular files and directories are handled; symlinks/special files are ignored implicitly; property payloads are raw file bytes with no schema interpretation.
- Study notes: root node is renamed to `""`, matching DT root naming conventions.

## `sources/bpf-next/scripts/dtc/libfdt/fdt.c`
- Purpose: core low-level libfdt routines for header sanity checks, tag walking, pointer bounds checks, and basic movement/copy of flattened trees.
- Important symbols/config: `fdt_ro_probe_()` validates magic/version/alignment; `fdt_header_size_()` and `fdt_check_header()` enforce layout invariants; `fdt_next_tag()` is the fundamental structure-block parser.
- Dependencies/integration: depends on `libfdt_env.h`, public `fdt.h`/`libfdt.h`, and internal helpers/macros like `can_assume()` and `fdt_offset_ptr_()`.
- Risks: many paths are optimized by `can_assume(...)` compile-time assumptions, so misuse with untrusted buffers can be dangerous if assumptions are wrong; arithmetic overflow guards are deliberate and central.
- Study notes: `fdt_move()` is a bounded `memmove` wrapper after validation, and `fdt_next_node()` builds on `fdt_next_tag()` to walk tree structure/depth.

## `sources/bpf-next/scripts/dtc/libfdt/fdt.h`
- Purpose: public on-disk-format definitions for flattened device trees.
- Important symbols/config: defines `struct fdt_header`, `struct fdt_reserve_entry`, `struct fdt_node_header`, `struct fdt_property`, magic/tag constants, and versioned header sizes.
- Dependencies/integration: consumed by libfdt and dtc; relies on `fdt32_t`/`fdt64_t` types from `libfdt_env.h`.
- Risks: this is structural ABI: field layout, constant values, and version sizes must stay stable for DTB compatibility.
- Study notes: `FDT_V16_SIZE` equals `FDT_V3_SIZE`; version 17 adds `size_dt_struct`.

## `sources/bpf-next/scripts/dtc/libfdt/fdt_addresses.c`
- Purpose: helpers around `#address-cells`/`#size-cells` and address-range property construction.
- Important symbols/config: `fdt_cells()` validates a single-cell property and caps against `FDT_MAX_NCELLS`; defaults are `2` address cells and `1` size cell when not found; `fdt_appendprop_addrrange()` encodes ranges.
- Dependencies/integration: built on libfdt property APIs and endian helpers; used by callers that need to append properly encoded address/size tuples.
- Risks: implementation only supports 1- or 2-cell address/size forms in `fdt_appendprop_addrrange()`; validates overflow when 64-bit values are narrowed to 32-bit encodings.
- Study notes: `#address-cells == 0` is treated as invalid in `fdt_address_cells()`.

## `sources/bpf-next/scripts/dtc/libfdt/fdt_empty_tree.c`
- Purpose: convenience routine to initialize a valid empty tree in a buffer.
- Important symbols/config: `fdt_create_empty_tree()` sequences `fdt_create()`, `fdt_finish_reservemap()`, root `fdt_begin_node("")`, `fdt_end_node()`, `fdt_finish()`, then `fdt_open_into()`.
- Dependencies/integration: assumes the lower-level sequential-write and reopen APIs are available and functioning.
- Risks: buffer sizing is delegated to underlying calls; any failure leaves the caller with an unusable partial blob.
- Study notes: reopening with `fdt_open_into()` normalizes the final blob into RW layout.

## `sources/bpf-next/scripts/dtc/libfdt/fdt_overlay.c`
- Purpose: full libfdt overlay engine, handling phandle relocation, fixups, conflict avoidance, merge, and symbol propagation.
- Important symbols/config: major phases are `overlay_adjust_local_phandles()`, `overlay_update_local_references()`, `overlay_fixup_phandles()`, `overlay_prevent_phandle_overwrite()`, `overlay_merge()`, and `overlay_symbol_update()`; fragment targeting uses `target` or `target-path`.
- Dependencies/integration: deeply uses libfdt traversal, read/write property APIs, `__fixups__`, `__local_fixups__`, and `__symbols__` conventions produced by dtc `-@`.
- Risks: overlay and base blobs may both be deliberately invalidated (`magic = ~0`) on failure; fixup parsing is strict and format-sensitive; phandle collision handling is nontrivial and recursive.
- Study notes: overwrite prevention is a distinct phase from simple delta-shifting, ensuring preexisting base phandles are preserved when overlay nodes land on existing subtrees.

## `sources/bpf-next/scripts/dtc/libfdt/fdt_ro.c`
- Purpose: read-only libfdt query layer for strings, paths, properties, phandles, aliases, traversal, stringlists, and compatibility matching.
- Important symbols/config: central walkers include `fdt_next_node()`, `fdt_first_subnode()`, `fdt_next_subnode()`, property offset APIs, and path resolution helpers; handles old-version quirks such as pre-v16 property realignment and fullpath node names.
- Dependencies/integration: builds on `fdt.c` primitives like `fdt_next_tag()` and `fdt_offset_ptr`; exposed APIs are the main consumer interface for read-only DTB inspection.
- Risks: many functions mix validation and fast paths via `can_assume(...)`; several searches are linear scans over the whole tree or property lists, favoring simplicity over performance.
- Study notes: aliases come from `/aliases`, symbols from `/__symbols__`, and phandle lookup accepts either `phandle` or `linux,phandle`.

## `sources/bpf-next/scripts/dtc/libfdt/fdt_rw.c`
- Purpose: writable libfdt mutation layer for properties, subnodes, reserve map entries, packing, and layout normalization.
- Important symbols/config: probe gate `fdt_rw_probe_()` enforces version/layout suitability; structural edits are implemented by splice helpers `fdt_splice_`, `fdt_splice_mem_rsv_`, `fdt_splice_struct_`, `fdt_splice_string_`; string table dedup uses `fdt_find_add_string_()`.
- Dependencies/integration: complements `fdt_ro.c`; many public mutators (`fdt_setprop_*`, `fdt_appendprop`, `fdt_add_subnode*`, `fdt_open_into`, `fdt_pack`) rely on careful offset updates across the three DTB blocks.
- Risks: in-place editing is offset-sensitive and space-limited; rollback is partial and controlled by `can_assume(NO_ROLLBACK)`; malformed layout returns `-FDT_ERR_BADLAYOUT` before mutation.
- Study notes: `fdt_open_into()` can reorder mispacked older blobs into a canonical v17-style writable layout before edits.

## `sources/bpf-next/scripts/dtc/libfdt/fdt_strerror.c`
- Purpose: maps libfdt error codes to printable symbolic names.
- Important symbols/config: `fdt_errtable[]` is indexed by negative error number using designated initializers via `FDT_ERRTABENT`; positive values mean valid offset/length, `0` means no error.
- Dependencies/integration: used by dtc utilities and libfdt callers for human-readable diagnostics.
- Risks: output is symbolic enum-like text only, not descriptive prose; new error codes require table updates or they fall back to `"<unknown error>"`.
- Study notes: the function deliberately treats positive returns as success-with-value, matching libfdt’s mixed offset/error API style.
