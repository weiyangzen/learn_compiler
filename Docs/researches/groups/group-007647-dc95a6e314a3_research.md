## `sources/systemtap/configure.ac`
- Purpose: top-level Autoconf script for SystemTap 5.5. It discovers toolchains, optional libraries, interpreter variants, feature gates, install paths, and emits `config.h`, generated scripts, and many `Makefile`s/sub-configures.
- Important configuration: dual Python detection is unusually explicit. `PYTHON` is forced toward Python 2 via `_AM_PYTHON_INTERPRETER_LIST`, `PYTHON3` is discovered separately, and `preferred_python` drives the shebang substitution for `dtrace.in`. Many compile-time defines originate here: `HAVE_LIBSQLITE3`, `HAVE_NSS`, `HAVE_OPENSSL`, `HAVE_DYNINST`, `ENABLE_SDT_PROBES`, `HAVE_LANGUAGE_SERVER_SUPPORT`, `HAVE_BPF_DECLS`, `HAVE_JAVA`, `STAP_EXTRA_VERSION`, `STAP_PREFIX`, and others.
- Dependencies: hard requirements include C/C++ compilers and, when translator builds are enabled, elfutils/libdw/libelf. Optional subsystems are gated by pkg-config or header/library probes for debuginfod, sqlite3, NSS, OpenSSL, Avahi, RPM, Dyninst, libvirt, libxml2, json-c, ncurses, SELinux, Java tooling, etc. Documentation paths depend on `latex`, `dvips`, `ps2pdf`, `xmlto`, and optionally `fop`.
- Integration role: this file is the contract between platform capabilities and the C++/Python sources in this subset. `coveragedb.*` is compiled only when `HAVE_LIBSQLITE3` is defined. `cscommon.*` and major parts of `csclient.*` rely on `HAVE_NSS`. `dtrace.in` becomes an executable script with a Python 2/3 shebang derived here. `dwarf_wrappers.*` depend on the elfutils minimums enforced here.
- Risks: feature logic is broad and stateful, so cached probes and cross-compilation edge cases can be subtle. Python 2 support is still first-class here, which is operationally fragile on modern systems. Some probes assume executable test programs or command availability rather than pure compile checks. String-based version checks elsewhere depend on the protocol/version values configured here.
- Study notes: trace any `#ifdef HAVE_*` in C/C++ back to this file first. The generated artifacts list near the end shows which scripts/binaries are configure-time products and which subdirectories are always configured.

## `sources/systemtap/coveragedb.cxx`
- Purpose: records translator-side coverage metadata into a per-kernel sqlite database and can print a text dump of used/unused probes, locals, functions, and globals.
- Important symbols: `print_coverage_info`, `update_coverage_db`, `has_table`, `has_index`, `sql_stmt`, `increment_element`, and the `sql_update_*` family. The database schema is a single `counts` table keyed by `(file, line, col, type, name)` plus a `tokens` unique index.
- Dependencies: compiled only under `#ifdef HAVE_LIBSQLITE3`. It depends heavily on `systemtap_session` layout from `session.h`, AST/source-location objects (`probe`, `functiondecl`, tokens, `source_loc`), and localized logging macros from `staputil.h`.
- Integration role: consumes semantic results already stored in `systemtap_session` after elaboration/analysis and persists “compiled” counts for coverage tracking. The DB filename is `s.data_path + "/" + s.kernel_release + ".db"`, so the coverage namespace is tied to kernel release.
- Risks: SQL is constructed by raw string concatenation with no escaping, so filenames/names containing quotes would break statements and could be injection-prone if hostile content reached source locations or names. Transactions use plain `begin`/`commit` with no rollback path. `executed` is present in schema but never updated. Error handling logs but generally keeps going. Table existence checks use `sqlite3_get_table`, which is simple but not scalable.
- Study notes: “coverage” here means compile-time inclusion/use, not runtime execution. The used/unused distinction comes from session vectors/maps populated elsewhere, so correctness depends on those earlier passes.

## `sources/systemtap/coveragedb.h`
- Purpose: declares the small coverage DB interface and the `coverage_element` value object used by the sqlite writer.
- Important symbols: `enum db_type` encodes probe/function/local/global kinds; `coverage_element` captures `(file, line, col, type, name, parent, compiled, executed)`; public API is `print_coverage_info(systemtap_session&)` and `update_coverage_db(systemtap_session&)`.
- Dependencies: includes `session.h` and `staptree.h` for `systemtap_session` and `source_loc`.
- Integration role: shared boundary between semantic/session code and the sqlite-backed coverage implementation. The constructor from `source_loc` normalizes source-position data into DB-ready fields.
- Risks: comments describe intended semantics like atomic compile/execute accounting, but the visible implementation only handles compiled counts. `parent` and `executed` exist structurally but are effectively unused in this subset.
- Study notes: the header comments are useful because they document the intended data model more fully than the `.cxx` currently implements.

## `sources/systemtap/csclient.cxx`
- Purpose: implements the compile-server client flow for passes 0-4: package a request, send it to a server backend, unpack the result, and materialize returned artifacts such as kernel modules and signing certs.
- Important symbols: `nss_get_client_backend`, `compile_server_client::passes_0_4`, `initialize`, `create_request`, `process_response`, `add_cmd_args`, and `add_localization_variables`. `passes_0_4` is the orchestration entrypoint.
- Dependencies: includes both backend headers (`client-nss.h` and optionally `client-http.h` under `HAVE_HTTP_SUPPORT`), plus `session.h`, `cscommon.h`, `staputil.h`, and probe instrumentation macros from `stap-probe.h`. Runtime uses `glob`, `times`, `gettimeofday`, filesystem helpers, and environment variables.
- Integration role: bridges CLI/session state to an abstract `client_backend`. It serializes script input, include paths, server args, script args, sysinfo, locale variables, and MOK fingerprints. On response, it reads an `rc` file, locates returned `.ko` modules, sets `s.module_name`, handles uprobes path differences by server protocol version, copies MOK certs, and flushes server stdout/stderr to local streams.
- Risks: `backend` is heap-allocated but never visibly deleted here. Version handling uses string comparison through `cs_protocol_version`; compatibility depends on that implementation. Response processing assumes particular directory layouts (`server/uprobes.ko` vs `uprobes/uprobes.ko`) and exactly one returned module. Error paths are mostly integer-return based, so partial state in `s` can persist.
- Study notes: the request package is built from already-filtered `s.server_args` rather than raw argv, so command-line sanitization likely happens earlier. STDIN script handling caches `cin` into `s.stdin_script`, which matters if reused across retries.

## `sources/systemtap/csclient.h`
- Purpose: defines the compile-server client abstraction layer and the concrete client session class interface.
- Important symbols: abstract `client_backend` with methods for request assembly, transport, response unpacking, localization/MOK metadata, and NSS-specific trust hooks; `compile_server_client` with public `passes_0_4`; factory `nss_get_client_backend`.
- Dependencies: depends on `cscommon.h`, `nss-server-info.h`, and `systemtap_session` via included headers. NSS-only methods are conditionally present under `#if HAVE_NSS`.
- Integration role: isolates transport/protocol details from higher-level compile-server workflow. Backends are responsible for packaging semantics and trust decisions; `compile_server_client` owns orchestration against session state.
- Risks: `client_backend` has a non-virtual destructor even though it is used polymorphically, which is unsafe if deleted through a base pointer. `compile_server_client` stores a raw `client_backend*` with no visible ownership cleanup. `show_server_compatibility()` is declared but not implemented in the provided subset.
- Study notes: this header is the best map of what a backend must provide. Look here first when tracing how HTTP and NSS transports plug into the compile-server path.

## `sources/systemtap/cscommon.cxx`
- Purpose: provides NSS-enabled compile-server/client shared utilities: protocol-version parsing, file IO helpers, module signing via MOKs, MOK generation, and MOK directory validation.
- Important symbols: `cs_protocol_version::~cs_protocol_version`, assignment operator, `operator<`, `read_from_file`, `get_cert_serial_number`, `mok_sign_file`, `generate_mok`, `sign_module`, `mok_dir_valid_p`.
- Dependencies: whole file is compiled only when `HAVE_NSS` is true. It relies on NSS/NSPR APIs, local cert/NSS helpers from `nsscommon.h`, filesystem/process helpers from `staputil.h`, and external tools such as `openssl`, `rm`, `mkdir`, and kernel `scripts/sign-file`.
- Integration role: centralizes signing support used by compile-server workflows. `sign_module` tries provided MOK fingerprints first, then generates a new MOK and emits user guidance for `mokutil --import`. `generate_mok` manages MOK storage under `server_cert_db_path()/moks`.
- Risks: `cs_protocol_version` manually owns a `char*` but defines no copy constructor, so default copying would risk double-free/use-after-free. `operator<` tokenizes numeric dotted versions, which is better than lexical compare, but elsewhere callers still compare protocol objects against string literals semantically. `generate_mok` shells out to `openssl` and `rm -rf`; failures are reported but recovery is limited. Temporary paths and concatenation around filenames are hand-built and deserve scrutiny.
- Study notes: the MOK config text is embedded here, so policy for generated signing certs lives in code, not external config. `read_from_file` is specialized to protocol-version parsing and intentionally reports stream errors with `errno` when possible.

## `sources/systemtap/cscommon.h`
- Purpose: shared declarations/macros for compile-server/client code, especially protocol versioning and MOK file naming.
- Important symbols: MOK filename macros, `CURRENT_CS_PROTOCOL_VERSION` set to `VERSION`, `cs_protocol_version`, and NSS-only declarations for signing/MOK helpers plus `thread_arg`.
- Dependencies: conditionally includes NSS/NSPR headers under `HAVE_NSS`.
- Integration role: establishes the version-compatibility model used by compile-server transport code. The comments document protocol feature changes around version `1.6`, including localization transfer and uprobes layout.
- Risks: `cs_protocol_version` exposes raw `const char *v` and custom memory management, which makes copy semantics fragile. The header advertises backward-compatibility policy, but the actual enforcement depends on client/server code not shown here.
- Study notes: the protocol comments are high-value for understanding why `csclient.cxx` branches on `< "1.6"` and why certain response-directory conventions exist.

## `sources/systemtap/dtrace.in`
- Purpose: Python wrapper implementing the DTrace-compatible `-h` and `-G` workflows for SystemTap SDT providers. It can generate headers from `.d` files and build stub object files containing semaphore definitions.
- Important symbols: `_HeaderCreator`, `_PypProvider`, `_ReProvider`, `mktemp_determ`, `main`. Header generation emits `DTRACE_PROBE*` macros and `_ENABLED()` checks around semaphore symbols in the `.probes` section. `mktemp_determ` uses deterministic SHA-256-derived temp names for reproducible builds.
- Dependencies: configure substitutes the shebang and `@prefix@/include`. Optional dependency on `pyparsing`; fallback parser uses line/string heuristics. External tools: `cpp` for `-C` preprocessing and `gcc` for compiling generated C into `.o`.
- Integration role: generated at configure time from `preferred_python`, then used as a build tool by consumers expecting DTrace-like semantics. It translates provider declarations into `sys/sdt.h`-based probe macros and semaphore objects compatible with SystemTap’s SDT ABI expectations.
- Risks: parser fallback is intentionally lossy; complex declarations may force downgrade from pyparsing to regex-based parsing. Generated C and SQL-like string assembly are straightforward but unescaped provider/probe names could be problematic if malformed inputs slip through. Temp-file creation retries on collisions but assumes local filesystem semantics. Python 2 compatibility paths are still present.
- Study notes: `-G` does not compile real probe logic; it generates a minimal C stub whose main purpose is the semaphore section. The deterministic temp naming is notable for build reproducibility and concurrent identical build behavior.

## `sources/systemtap/dwarf_wrappers.cxx`
- Purpose: implements DWARF/libdw/libdwfl helper routines for error reporting and for reconstructing human-readable type declarations from DWARF DIE graphs.
- Important symbols: `dwfl_assert`, `dwarf_assert`, compatibility shims `dwarf_decl_file_integrate` / `dwarf_decl_line_integrate`, internal `dwarf_type_name` recursion, `dwarf_subroutine_name`, public `dwarf_type_decl`, `dwarf_type_name` overloads.
- Dependencies: uses elfutils `libdwfl`/`libdw`, DWARF tag/attribute constants, and `semantic_error` plus formatting helpers from local headers.
- Integration role: wraps low-level elfutils APIs into SystemTap-style exceptions and higher-level type-string reconstruction. The type printer understands base/typedef/class/struct/union/enum types, pointer/reference/array/cv/restrict modifiers, function-pointer/subroutine types, and a special-case mapping of `struct __va_list_tag*` to `va_list`.
- Risks: type rendering is heuristic and intentionally partial; unknown tags return failure. Recursion through modifier chains assumes sane DWARF graphs. Old-elfutils compatibility code increases branchiness. Error behavior is exception-based, so callers must be prepared for `semantic_error`.
- Study notes: subroutine types are the tricky case: the code first unwinds modifiers, then re-inserts them into `return_type (modifier) (params)` form. The compatibility shim explains why the header overrides `dwarf_decl_file`/`dwarf_decl_line` on older elfutils.

## `sources/systemtap/dwarf_wrappers.h`
- Purpose: header for DWARF/libdw/libdwfl safety wrappers, compatibility macros, attribute/tag backfills for older elfutils, and type-name/declaration helpers.
- Important symbols: feature backfill macros for `DW_AT_linkage_name`, `DW_TAG_GNU_call_site`, `DW_AT_GNU_tail_call`, `DW_ATE_UTF`; assertion macros `DWFL_ASSERT` and `DWARF_ASSERT`; safe wrappers `DWARF_LINENO`, `DWARF_LINEADDR`, `DWARF_LINESRC*`, `DWARF_LINEPROLOGUEEND`; inline `dwarf_attr_die`; inline `dwarf_linkage_name`; declarations for `dwarf_type_decl` / `dwarf_type_name`.
- Dependencies: includes `config.h`, elfutils headers, and DWARF headers. Behavior depends on `_ELFUTILS_PREREQ(...)` checks.
- Integration role: provides the safer, normalized DWARF access surface likely used throughout translator code. `dwarf_attr_die` is especially important because it integrates attributes and resolves `DW_AT_signature`/`DW_TAG_type_unit` indirections when fetching `DW_AT_type`.
- Risks: the convenience macros/assertions throw on failure rather than returning status, so misuse can turn routine lookup failures into hard semantic errors. Compatibility macro definitions can mask API differences but also hide when newer semantics are unavailable.
- Study notes: `dwarf_attr_die` is more than a thin wrapper; it canonicalizes type DIE lookup across split/type-unit cases. That behavior is central when reading downstream type-analysis code.
