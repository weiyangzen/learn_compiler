## `sources/bpf-next/scripts/gen-btf.sh`
- Purpose: wraps kernel BTF generation for one ELF target, handling the split between `vmlinux` output and module embedding. It drives `pahole`, `resolve_btfids`, and `objcopy`.
- Important flow: `--btf_base` switches mode to `module`; otherwise mode is `vmlinux`. `gen_btf_data()` emits detached BTF via `pahole` and post-processes it with `resolve_btfids`. `gen_btf_o()` builds `${ELF_FILE}.btf.o` containing only `.BTF`; `embed_btf_data()` injects `.BTF`, optional `.BTF.base`, and patches `.BTF_ids` into modules.
- Dependencies/config: uses many build env vars (`PAHOLE`, `RESOLVE_BTFIDS`, `CC`, `OBJCOPY`, `CLANG_FLAGS`, `KBUILD_*`, `objtree`). `is_enabled()` reads `${objtree}/include/config/auto.conf`; `KBUILD_VERBOSE` enables shell tracing.
- Integration role: produces `${1}.btf.o` and `${1}.BTF_ids` for `vmlinux`, or mutates a module ELF in place. The comment explicitly says `scripts/link-vmlinux.sh` consumes the `vmlinux` outputs.
- Risks/study notes: the `ET_REL` rewrite uses a raw `dd` patch at ELF header offset 16, so correctness depends on endianness detection and ELF layout assumptions. Cleanup behavior differs by mode. Failures in toolchain setup are fatal because of `set -e`.

## `sources/bpf-next/scripts/gen-crc-consts.py`
- Purpose: generates C constants/tables for CRC implementations, including slice-by-N tables and carryless-multiply constants for RISC-V and x86.
- Important symbols: polynomial helpers `clmul()`, `div()`, `reduce()`, `bitreflect()`, `fmt_poly()`. `CrcVariant` normalizes generator polynomials into `G(x)` with the top bit restored and optionally reflected for LSB-first CRCs.
- Output modes: `gen_slicebyN_tables()`, `gen_riscv_clmul_consts()`, and `gen_x86_pclmul_consts()` are selected from CLI `CONSTS_TYPE`. The x86 path computes fold constants for fixed distances plus Barrett reduction constants; the RISC-V path emits constants parameterized by 32/64-bit word size.
- Dependencies/integration: standalone Python 3 script printing C declarations/macros to stdout; consumers are expected to redirect the generated code into kernel sources or generated headers.
- Risks/study notes: input parsing is strict and mostly assert-based. The x86 LSB-first logic has subtle polynomial adjustments for instruction bit numbering and for reusing constants during final reduction; that is the main place to study if generated values look non-intuitive.

## `sources/bpf-next/scripts/gen-randstruct-seed.sh`
- Purpose: generates a random seed file and a hashed-seed header for randstruct-related builds.
- Important flow: reads 32 bytes from `/dev/urandom` via `od`, writes the hex seed to `$1`, computes `sha256sum`, and writes `#define RANDSTRUCT_HASHED_SEED "..."` to `$2`.
- Dependencies/integration: depends on `od`, `tr`, `sha256sum`, and writable output paths. It is a pure build helper with no validation beyond shell default behavior.
- Risks/study notes: no temp-file or atomic-write handling, no argument count checks, and no hardening around tool availability. The raw seed and hashed seed are deliberately split across two outputs.

## `sources/bpf-next/scripts/gen_packed_field_checks.c`
- Purpose: generator program that prints preprocessor macros for validating arrays of packed-field descriptors.
- Important symbols: `MAX_PACKED_FIELD_SIZE` is hard-coded to `50`. It emits `CHECK_PACKED_FIELDS_1` through `CHECK_PACKED_FIELDS_50`, then a dispatching `CHECK_PACKED_FIELDS(fields)` macro built from nested `__builtin_choose_expr`.
- Dependencies/integration: the generated macros assume downstream definitions of `CHECK_PACKED_FIELD`, `ARRAY_SIZE`, and `BUILD_BUG_ON_MSG`. This file itself only uses `stdio.h`.
- Risks/study notes: the fallback expression intentionally fails compilation if the array grows past 50 elements, so the generated file must be regenerated when limits change. The recursion pattern is simple but creates deeply nested macro expansions.

## `sources/bpf-next/scripts/gendwarfksyms/Makefile`
- Purpose: Kbuild recipe for the host tool `gendwarfksyms`.
- Important configuration: `hostprogs-always-y += gendwarfksyms`; object list includes `gendwarfksyms.o`, `cache.o`, `die.o`, `dwarf.o`, `kabi.o`, `symbols.o`, and `types.o`.
- Dependencies/integration: links against `-ldw -lelf -lz`, so this tool depends on elfutils and zlib on the host. It is clearly a host-side DWARF/ELF analysis utility.
- Risks/study notes: build portability is mostly dictated by host availability of libdw/libelf/zlib headers and libraries.

## `sources/bpf-next/scripts/gendwarfksyms/cache.c`
- Purpose: tiny integer cache used by `gendwarfksyms` for repeated lookups keyed by `unsigned long`.
- Important symbols: `cache_set()`, `cache_get()`, `cache_init()`, `cache_free()`. Backed by a kernel-style hash table of `struct cache_item`.
- Dependencies/integration: depends on host-side `hash.h`, `hashtable.h`, and `xmalloc` via `gendwarfksyms.h`. Used for things like source-file classification and “already expanded” tracking.
- Risks/study notes: `cache_set()` never replaces existing entries, so repeated sets for the same key accumulate duplicates. `cache_get()` returns the first match, so callers implicitly assume write-once semantics.

## `sources/bpf-next/scripts/gendwarfksyms/die.c`
- Purpose: global DIE cache for `gendwarfksyms`, keyed by `(die address, die_state)`, plus fragment storage for rendered type pieces.
- Important symbols: `die_map_get()`, `__die_map_get()`, `die_map_free()`, `die_map_add_string()`, `die_map_add_linebreak()`, `die_map_add_die()`. `DIE_HASH_BITS` defines hash-table size; `map_hits`/`map_misses` collect cache stats.
- Dependencies/integration: stores rendered DIE content as a list of `struct die_fragment` entries (`STRING`, `LINEBREAK`, `DIE`) which later drive type expansion in `types.c`.
- Risks/study notes: global mutable cache means lifecycle matters; `die_map_free()` is the real reset point. Empty FQN strings are treated specially to avoid freeing string literals. Cache identity is address-based, so it assumes stable libdw DIE addresses within a run.

## `sources/bpf-next/scripts/gendwarfksyms/dwarf.c`
- Purpose: core DWARF walker for `gendwarfksyms`. It locates exported symbols, renders canonical type strings into DIE-fragment caches, resolves fully qualified names, and applies stable-kABI rules.
- Important areas:
  - Attribute helpers: `get_*_attr()` wrappers around libdw accessors.
  - FQN pass: `resolve_fqns()` populates `DIE_FQN` cache entries across namespaces/classes/structs.
  - Rendering: many `process_*_type()` handlers serialize DWARF tags into a normalized textual form.
  - Expansion control: `process_type()` uses per-symbol `expansion_cache` to expand struct/union/enum/class bodies only once and stores either `DIE_COMPLETE` or `DIE_UNEXPANDED`.
  - Export discovery: `process_exported_symbols()` matches requested symbol names and processes `DW_TAG_subprogram` / `DW_TAG_variable`.
- Stable-kABI logic: `get_union_kabi_status()`, `is_kabi_ignored()`, and related helpers recognize `__kabi_reserved*`, `__kabi_ignored*`, and `__kabi_renamed*` conventions to preserve versioning across layout-compatible backports.
- Dependencies/integration: tightly coupled to `symbols.c`, `die.c`, `kabi.c`, and libdw/libdwfl. `process_cu()` is the per-compilation-unit entry point used by the CLI driver.
- Risks/study notes: behavior is intentionally strict; unexpected DWARF shapes call `error()`. Formatting state (`do_linebreak`, `indentation_level`) is global, not reentrant. The stable-mode ABI logic relies on very specific struct/union patterns and naming conventions.

## `sources/bpf-next/scripts/gendwarfksyms/examples/kabi.h`
- Purpose: example/user-facing macro layer for embedding kABI rules and layout-preserving replacement patterns into C code.
- Important symbols: rule emitters `KABI_DECLONLY`, `KABI_ENUMERATOR_IGNORE`, `KABI_ENUMERATOR_VALUE`, `KABI_BYTE_SIZE`, `KABI_TYPE_STRING`; layout helpers `KABI_RESERVE`, `KABI_RESERVE_ARRAY`, `KABI_IGNORE`, `KABI_REPLACE`, `KABI_USE`, `KABI_USE2`, `KABI_USE_ARRAY`.
- Dependencies/integration: `___KABI_RULE` writes NUL-separated records into `.discard.gendwarfksyms.kabi_rules`, which `kabi.c` later parses. The union-based replace helpers use `_Static_assert` to enforce size/alignment compatibility.
- Risks/study notes: these macros only encode rules and basic layout assertions; they do not prove semantic ABI compatibility. The section format version is hard-coded in the string prefix `"1\0"`.

## `sources/bpf-next/scripts/gendwarfksyms/examples/kabi_ex.c`
- Purpose: concrete translation unit that instantiates the example types from `kabi_ex.h` so DWARF and exported-variable type information exist for testing.
- Important symbols: global objects `e0`, `e1`, `ex0a`…`ex5b`, `ex6a`.
- Dependencies/integration: intended to be compiled and then analyzed by `gendwarfksyms --stable`, as described in the paired header comments.
- Risks/study notes: there is almost no logic here; it is purely fixture material for exercising the stable-kABI machinery.

## `sources/bpf-next/scripts/gendwarfksyms/examples/kabi_ex.h`
- Purpose: example/test corpus for `gendwarfksyms --stable`, with embedded `FileCheck` expectations documenting intended serialized type output and version-expansion behavior.
- Important coverage: declaration-only treatment, enum member ignore/value override, reserved-field reuse, reserved arrays, ignored alignment-hole fields, field replacement, byte-size override, type-string override, and symbol-level type-string override.
- Dependencies/integration: relies on `kabi.h` macros and comments describing how to compile and validate with `FileCheck`. It doubles as documentation for the stable mode contract.
- Risks/study notes: the comments are the actual spec here. The examples make explicit that some features are safe only under narrow ABI assumptions; the tool preserves versions, but correctness remains the user’s responsibility.

## `sources/bpf-next/scripts/gendwarfksyms/examples/symbolptr.c`
- Purpose: example showing how `__gendwarfksyms_ptr_*` symbols preserve type information when the real exported symbol lacks DWARF, especially under Clang.
- Important symbols: `__GENDWARFKSYMS_EXPORT(sym)` emits a typed pointer in `.discard.gendwarfksyms`. It is used for `f`, `g`, and `p`.
- Dependencies/integration: matched by `symbols.c:is_symbol_ptr()` and consumed by `dwarf.c:save_symbol_ptr()`. This is the fallback path for externally defined functions/variables.
- Risks/study notes: correctness depends on `typeof(sym)` exactly matching the exported symbol’s signature. A mismatched helper symbol would silently feed wrong type information into versioning.

## `sources/bpf-next/scripts/gendwarfksyms/gendwarfksyms.c`
- Purpose: CLI front-end for DWARF-based symbol version generation.
- Important symbols/config: global flags `debug`, `dump_dies`, `dump_die_map`, `dump_types`, `dump_versions`, `stable`, and `symtypes`. `usage()` documents `--stable` and `--symtypes`.
- Important flow: reads exported symbol names from stdin, then for each input ELF file opens it, reads symtab and kABI rules, creates an offline `Dwfl`, iterates compilation units via `process_cu()`, then calls `generate_symtypes_and_versions()` and `die_map_free()`.
- Dependencies/integration: uses libdwfl callbacks for offline analysis. `symbol_print_versions()` emits final `#SYMVER` lines; optional symtypes output is written to the user-specified file.
- Risks/study notes: all errors are fatal. Symbol input is a separate protocol over stdin, so caller/build integration must supply the correct export list before invoking the tool.

## `sources/bpf-next/scripts/gendwarfksyms/gendwarfksyms.h`
- Purpose: shared API/config header for the `gendwarfksyms` subtool.
- Important symbols: logging/error macros, `check()`/`checkp()` wrappers, symbol/DIE/cache/state structs, and cross-module function declarations. It also defines DWARF tag aliases like `DW_TAG_member_type`.
- Dependencies/integration: centralizes the contract across `symbols.c`, `die.c`, `dwarf.c`, `kabi.c`, and `types.c`. Pulls in elfutils headers plus lightweight host helpers from `hash.h`, `hashtable.h`, and `xalloc.h`.
- Risks/study notes: `error()` exits immediately, so internal modules are written as “fail-fast” utilities rather than reusable libraries. `addr_hash()` truncates through `hash_ptr`, so collision resistance is intentionally modest.

## `sources/bpf-next/scripts/gendwarfksyms/kabi.c`
- Purpose: parses and serves stable-kABI override rules stored in `.discard.gendwarfksyms.kabi_rules`.
- Important symbols: rule tags `declonly`, `enumerator_ignore`, `enumerator_value`, `byte_size`, `type_string`; `kabi_read_rules()`; public lookup helpers `kabi_is_declonly()`, `kabi_get_enumerator_value()`, `kabi_get_byte_size()`, `kabi_get_type_string()`.
- Dependencies/integration: uses libelf to find and parse the custom section, then exposes hash-backed lookups for `dwarf.c` and `types.c`. Only active when global `stable` is enabled.
- Risks/study notes: the section format is strict: four NUL-terminated fields per entry and version string `"1"`. Numeric rule values are parsed with `strtoul(..., 10)`, so only decimal values are accepted here.

## `sources/bpf-next/scripts/gendwarfksyms/symbols.c`
- Purpose: manages exported-symbol state, including names from stdin, addresses from ELF symtabs, fallback pointer DIEs, and final CRCs.
- Important symbols: `symbol_read_exports()`, `symbol_read_symtab()`, `symbol_get()`, `symbol_set_die()`, `symbol_set_ptr()`, `symbol_set_crc()`, `symbol_print_versions()`. `SYMBOL_PTR_PREFIX` normalization makes `__gendwarfksyms_ptr_foo` map back to `foo`.
- Dependencies/integration: feeds `dwarf.c` with symbol lookup/matching and receives computed CRCs from `types.c`. Uses libelf to iterate global symbols, including extended section indexes.
- Risks/study notes: same-address aliases are deliberately coalesced so one type/CRC can apply to multiple symbol names. The matching rules are name- and address-sensitive; odd symtab layouts can produce warnings or ambiguous propagation.

## `sources/bpf-next/scripts/gendwarfksyms/types.c`
- Purpose: turns cached DIE fragments into reusable type expansions and computes symbol CRCs from fully expanded type strings.
- Important symbols:
  - `type_expansion` and `type_map`: store the longest known expansion per named type.
  - `type_expand()` / `__type_expand()`: convert DIE fragments into either literal text or type references like `s#name`, `u#name`, `e#name`, `t#name`.
  - `type_parse()`: parses kABI type-string overrides into the same fragment form.
  - `calculate_version()`: recursively expands references once per calculation and feeds zlib `crc32`.
- Dependencies/integration: consumes `die_map` built by `dwarf.c`, stable overrides from `kabi.c`, and symbol identities from `symbols.c`. `generate_symtypes_and_versions()` is the public orchestration entry point.
- Risks/study notes: expansion chooses the longest available cached form for a type, which is a policy choice worth remembering when multiple partial expansions exist. Override parsing is hand-written and assumes a constrained reference syntax.

## `sources/bpf-next/scripts/generate_builtin_ranges.awk`
- Purpose: generates builtin-module address ranges from `modules.builtin`, `vmlinux.map`, and optionally `vmlinux.o.map`.
- Important flow:
  - Pass 1 builds the set of builtin module names.
  - Pass 2 parses section bases, sizes, anchors, and subsection addends from the linker map, with format-normalization for both GNU ld and LLVM lld.
  - Pass 3 groups contiguous object ranges by builtin module, optionally consulting `vmlinux.o.map` when final linking used `vmlinux.a`.
  - `END` emits sorted anchor/range records.
- Dependencies/integration: inspects `.cmd` files to map objects back to `DKBUILD_MODFILE` or `RUST_MODFILE`. Output is clearly meant for downstream tools that need module ownership of loaded address ranges.
- Risks/study notes: this is a stateful text parser with many format assumptions. The “strip high hex digits” trick for addresses is explicitly justified in comments, so portability depends on kernel address-space conventions.

## `sources/bpf-next/scripts/generate_initcall_order.pl`
- Purpose: builds a linker script that preserves initcall ordering across objects and archives.
- Important symbols: `find_initcalls()` parses `nm --defined-only` output for `__initcall__...` symbols, extracting module, counter, source line, function name, and initcall level. `generate_initcall_lds()` groups results by level and emits `SECTIONS` clauses.
- Dependencies/config: requires `NM` in the environment and optionally `PARALLELISM`; uses `objtree` to prefix input file paths. Child processing is parallelized with `open(..., '-|')`, `IO::Select`, and `waitpid`.
- Integration role: produces linker-script fragments controlling `.initcall*.init` ordering, with special handling for `con` initcalls.
- Risks/study notes: symbol regexes encode a naming convention; any compiler or macro change that renames initcall sections will break parsing. Archive handling depends on `nm` output boundaries (`path:` lines).

## `sources/bpf-next/scripts/generate_rust_analyzer.py`
- Purpose: generates `rust-project.json` for `rust-analyzer` from a kernel build tree.
- Important flow: reads generated rustc cfgs, constructs a crate graph for sysroot crates and in-tree Rust support crates, marks proc-macro crates with dylib paths, and adds generated-source crates (`bindings`, `uapi`, `kernel`) with `include_dirs` including `objtree`.
- Dependencies/config: uses `RUSTC` from the environment to query crate names and proc-macro filenames. Reads `scripts/Makefile` to include script crates and scans `samples`/`drivers` or `exttree` for Rust crate roots based on `Makefile`/`Kbuild`.
- Integration role: editor/tooling support only; the output JSON is not part of kernel runtime behavior.
- Risks/study notes: crate discovery is partly hard-coded and partly heuristic. The sysroot dependency graph is manually mirrored from Cargo metadata; that graph must be kept aligned with upstream Rust changes.

## `sources/bpf-next/scripts/generate_rust_target.rs`
- Purpose: emits a custom rustc target-spec JSON derived from kernel config.
- Important symbols: lightweight JSON value model (`Value`, `TargetSpec`), `KernelConfig::from_stdin()`, `KernelConfig::has()`, and `rustc_version_atleast()`.
- Architecture handling: explicitly supports custom emission mainly for `X86_64` and UML `X86_32`; it panics for ARM/ARM64/RISCV/LOONGARCH with comments that built-in targets should be used or the arch is unsupported.
- Config-driven features: sets ABI, data layout, target features, retpoline/SLS hardening flags, sanitizers, pointer width encoding differences across rustc versions, and optional big-endian override.
- Risks/study notes: the serializer intentionally omits general JSON escaping, so it is only safe because values are tightly controlled. The program expects every non-comment input line to contain `=`.

## `sources/bpf-next/scripts/genksyms/Makefile`
- Purpose: host-tool build recipe for classic `genksyms`.
- Important configuration: `genksyms-objs := genksyms.o parse.tab.o lex.lex.o`, with extra `-I $(src)` for generated parser/lexer source and an explicit dependency from `lex.lex.o` to `parse.tab.h`.
- Integration role: wires the yacc/flex-based symbol versioning tool into Kbuild.
- Risks/study notes: correctness depends on generated parser artifacts and include-path handling for generated C files.

## `sources/bpf-next/scripts/genksyms/genksyms.c`
- Purpose: classic source-based symbol version generator that parses declarations, expands referenced types, and computes CRCs for exported symbols.
- Important symbols:
  - CRC logic: `partial_crc32()`, `crc32()`.
  - Symbol table: `find_symbol()`, `add_symbol()`, `add_reference_symbol()`.
  - Enum handling: `process_enum()` synthesizes implicit enumerator values.
  - Expansion/versioning: `expand_and_crc_sym()` recursively expands typedefs/enums/structs/unions; `export_symbol()` prints `#SYMVER`.
- CLI/config: supports debug, dump expanded defs, read reference file, dump types, preserve reference modversions, and warnings mode.
- Dependencies/integration: relies on yacc/flex parser entry `yyparse()` and shared token/type structures from `genksyms.h`. It is the older parallel to `gendwarfksyms`, but based on parsed source instead of DWARF.
- Risks/study notes: many behaviors are global and order-sensitive. The code explicitly notes that bad reference files can segfault in one expansion path. `-V` prints a version string but does not exit immediately.

## `sources/bpf-next/scripts/genksyms/genksyms.h`
- Purpose: shared declarations for the `genksyms` parser and symbol engine.
- Important symbols: `enum symbol_type`, `enum symbol_status`, `struct string_list`, `struct symbol`, parser prototypes, and `YYSTYPE` definition as `struct string_list **`.
- Dependencies/integration: defines the memory-allocation helpers `xmalloc`/`xstrdup` used throughout the old toolchain. Also exposes `dont_want_type_specifier`, which the parser/lexer likely coordinate on.
- Risks/study notes: this header encodes parser data-structure layout, so yacc/flex output and `genksyms.c` are tightly coupled.

## `sources/bpf-next/scripts/genksyms/keywords.c`
- Purpose: reserved-word table for the `genksyms` lexer/parser.
- Important symbols: `keywords[]` maps GNU/C keywords and kernel-specific tokens to parser token IDs; `is_reserved_word()` does a linear lookup.
- Coverage: includes GCC spellings (`__attribute__`, `__typeof__`, etc.), C11 `_Static_assert`, x86 segment qualifiers, and `__GENKSYMS_EXPORT_SYMBOL`.
- Integration role: helps tokenize declarations into the reduced type language used for symbol version hashing.
- Risks/study notes: the table is manual. If new language keywords or compiler builtins matter for exported type parsing, this file has to be updated explicitly.

## `sources/bpf-next/scripts/get_maintainer.pl`
- Purpose: maintainer-discovery tool for patches or files, combining MAINTAINERS pattern matching with optional VCS history, blame, mailmap, keyword scanning, and interactive selection.
- Important subsystems:
  - MAINTAINERS parsing into `@typevalue`, including `F/X` pattern normalization and `K` keyword collection.
  - Patch/file parsing to collect touched files, `Fixes:` commits, blame ranges, and inline keywords.
  - VCS abstraction for git and hg (`%VCS_cmds_*`) to mine authors/signers/blame.
  - Email normalization/deduplication, RFC822 validation, and `.mailmap` support.
  - Self-test mode for MAINTAINERS quality checks.
- Dependencies/config: large set of CLI flags; can read `.get_maintainer.conf` and `.get_maintainer.ignore`; expects to run inside or against a kernel tree unless `--no-tree`-style settings are used.
- Integration role: developer workflow script for CC list generation and metadata lookup.
- Risks/study notes: it is heavily heuristic and regex-driven. Output can vary significantly with repo state, VCS availability, config files, and patch formatting. The script is large enough that studying it is easiest by following the main data flow: parse inputs -> match sections -> enrich with VCS -> format output.

## `sources/bpf-next/scripts/git-resolve.sh`
- Purpose: resolves a short Git commit ID to a full SHA-1, optionally disambiguating by subject or searching by subject in `--force` mode.
- Important symbols: `convert_to_grep_pattern()` escapes a subject and turns literal `...` into a wildcard regex; `git_resolve_commit()` does the actual resolution; `run_selftest()` codifies expected behavior.
- Dependencies/integration: requires Git and assumes repository history availability. The optional subject is parsed from remaining command-line text, including loose stripping of `("...")`.
- Risks/study notes: subject parsing and escaping are shell/sed-heavy and intentionally permissive. `--force` searches only a limited recent window (`git log ... -10`), so it is a heuristic fallback rather than a guaranteed resolver.

## `sources/bpf-next/scripts/headerdep.pl`
- Purpose: detects cycles in header `#include <...>` graphs or emits the graph in GraphViz format.
- Important symbols: `parse_all()` builds the dependency map with line numbers, `detect_cycles()` searches for recursive inclusion chains, `print_cycle()` formats GCC-like warnings, and `graph()` emits DOT edges.
- Dependencies/config: supports `-I` include dirs, `--all`, and `--graph`. Searches headers by walking the configured include roots.
- Integration role: developer diagnostic helper for header hygiene.
- Risks/study notes: only angle-bracket includes are parsed; quoted includes and preprocessor conditionals are ignored. The tool is therefore a structural approximation, not a full preprocessor simulation.

## `sources/bpf-next/scripts/headers_install.sh`
- Purpose: sanitizes kernel headers for user-space export.
- Important flow: validates arguments and SPDX text, rewrites/removes kernel-only annotations with `sed`, runs `scripts/unifdef -U__KERNEL__ -D__EXPORTED_HEADERS__`, then scans the result for leaked `CONFIG_*` identifiers.
- Important rewrites: strips `__user/__force/__iomem`, removes `linux/compiler.h`, rewrites `__packed` to `__attribute__((packed))`, and wraps `inline/asm/volatile` as `__inline__/__asm__/__volatile__`.
- Dependencies/integration: part of headers-install flow; expects `scripts/unifdef` and a sed with `-E`. Output is a transformed header suitable for user space.
- Risks/study notes: this is text-rewrite based, so unusual formatting or macro layering can be fragile. The final `CONFIG_*` leak detector is also textual, not semantic.

## `sources/bpf-next/scripts/include/array_size.h`
- Purpose: tiny host-side helper defining `ARRAY_SIZE(arr)`.
- Important symbol: `#define ARRAY_SIZE(arr) (sizeof(arr) / sizeof((arr)[0]))`.
- Integration role: shared by scripts/host utilities that need a kernel-like array-length macro without pulling larger headers.
- Risks/study notes: unlike the full kernel macro, this version does not guard against pointers masquerading as arrays.

## `sources/bpf-next/scripts/include/hash.h`
- Purpose: lightweight host-side hashing helpers used by scripts-side hash tables.
- Important symbols: `hash_str()` implements FNV-32 over strings; `hash_32()` is a simple multiplicative hash using `GOLDEN_RATIO_32`; `hash_ptr()` hashes pointers through `hash_32`.
- Integration role: supports the kernel-style `hashtable.h` usage in `gendwarfksyms`, `genksyms`, and related host tools.
- Risks/study notes: `hash_ptr()` truncates pointers to `unsigned int`, so collisions are expected on 64-bit hosts. This is acceptable only because the surrounding tables do full key comparison on lookup.
