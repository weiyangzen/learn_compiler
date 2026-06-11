## `sources/sysprof/contrib/elfparser/demangle.cpp`
- Purpose: thin C++ wrapper around `abi::__cxa_demangle()` for C++ symbol names.
- Key symbols/config: `sysprof_cplus_demangle()` returns a newly allocated GLib string or `NULL`; converts the libstdc++/libc++ heap result into `g_strdup()` ownership.
- Dependencies/integration: depends on `<cxxabi.h>`, `free()`, and GLib allocation semantics; used by `elf_demangle()` in `elfparser.c`.
- Risks/study notes: ignores `status`, so all failures collapse to `NULL`; ABI availability is toolchain-dependent, but ownership behavior is clear and safe.

## `sources/sysprof/contrib/elfparser/demangle.h`
- Purpose: internal declaration for the C++ demangler helper.
- Key symbols/config: `G_GNUC_INTERNAL gchar *sysprof_cplus_demangle (const gchar *name);`; wrapped in `G_BEGIN_DECLS` for C linkage.
- Dependencies/integration: pulls in `<glib.h>` and is consumed by C code in the ELF parser.
- Risks/study notes: hidden visibility matches static/internal use; no public ABI surface here.

## `sources/sysprof/contrib/elfparser/elfparser.c`
- Purpose: lightweight ELF reader for symbol lookup, build-id/debuglink extraction, `.eh_frame` access, CRC32, and demangling support for Sysprof symbolization.
- Key symbols/config: opaque `ElfParser`, `ElfSym`, `Section`; macro-based field accessors (`GET_FIELD`, `MAKE_*_ACCESSOR`) for 32/64-bit ELF; lazy symbol-table loading via `read_symbols()`; `elf_demangle()` tries Rust first, then C++, else returns original name.
- Dependencies/integration: depends on GLib, `GMappedFile`, ELF headers, `madvise()`, and internal Rust/C++ demanglers; container-aware file opening rewrites paths through `/var/run/host`; integrates with downstream unwinding/symbol resolution by returning text-relative symbol addresses.
- Risks/study notes: explicitly assumes host endianness and does very limited bounds/error validation, so malformed ELF input could be risky; symbol lookup only indexes `.text` `STT_FUNC` symbols from `.symtab`/`.dynsym`; `do_lookup()` is recursive binary search over sorted addresses, then size/text-range filters refine hits.

## `sources/sysprof/contrib/elfparser/elfparser.h`
- Purpose: C API for the internal ELF parser and symbol lookup helpers.
- Key symbols/config: constructors from raw data, mmap, or filename; query APIs for debug link, build-id, frame sections, CRC32, symbol lookup/name/address/range; fallback `NT_GNU_BUILD_ID` define.
- Dependencies/integration: GLib types and `GMappedFile`; the comments define “file coordinates” for address lookup, which is important for callers feeding sampled instruction addresses.
- Risks/study notes: exposed `ElfSym` stays opaque and parser-owned; callers must preserve parser lifetime while using returned symbol pointers.

## `sources/sysprof/contrib/elfparser/meson.build`
- Purpose: builds the `elfparser` static library and dependency wrapper.
- Key symbols/config: source set is `demangle.cpp`, `rust-demangle.c`, `elfparser.c`; `gnu_symbol_visibility: 'hidden'`; dependency only requires `glib-2.0`.
- Dependencies/integration: declared as `libelfparser_static_dep` with local include dir and link target; consumed from the broader Sysprof build.
- Risks/study notes: mixing C and C++ means toolchain support for both languages is required in the parent project.

## `sources/sysprof/contrib/elfparser/rust-demangle.c`
- Purpose: bundled Rust symbol demangler implementation supporting legacy and v0 mangling schemes, adapted for Sysprof.
- Key symbols/config: `sysprof_rust_demangle_with_callback()` streams output through a callback; `sysprof_rust_demangle()` builds a heap string; parser/demangler state lives in `struct rust_demangler`; verbose flag is `RUST_DEMANGLE_FLAG_VERBOSE`.
- Dependencies/integration: imported upstream code with Sysprof prefixing and GLib string duplication; `elf_demangle()` prefers this before C++ demangling because some legacy Rust symbols partially demangle as C++.
- Risks/study notes: large hand-written parser with many correctness checks and backreferences, so it is parser-sensitive code worth fuzzing; uses `malloc`/`realloc` internally and only converts to `g_strdup()` at the public string-returning boundary.

## `sources/sysprof/contrib/elfparser/rust-demangle.h`
- Purpose: internal header for Rust demangling entry points.
- Key symbols/config: exports hidden `sysprof_rust_demangle_with_callback()` and `sysprof_rust_demangle()`; defines `RUST_DEMANGLE_FLAG_VERBOSE`.
- Dependencies/integration: GLib visibility macros plus standard `stdbool.h`/`stddef.h`; included by `elfparser.c` and the implementation itself.
- Risks/study notes: internal visibility keeps this out of public ABI, which is appropriate for bundled third-party code.

## `sources/sysprof/contrib/linereader/line-reader-private.h`
- Purpose: tiny inline line-splitting helper over an in-memory mutable buffer.
- Key symbols/config: `LineReader` tracks `contents`, `length`, `pos`; `line_reader_init()` accepts `length < 0` to mean `strlen()`; `line_reader_next()` returns pointers into the original buffer and strips `\r` in CRLF.
- Dependencies/integration: header-only, GLib assertions, C string routines; intended for private internal parsing paths.
- Risks/study notes: no copying occurs, so caller must preserve buffer lifetime; typo in comment (“Ingore”) is harmless; last line without trailing newline is supported.

## `sources/sysprof/contrib/linereader/meson.build`
- Purpose: declares the linereader dependency wrapper.
- Key symbols/config: `liblinereader_deps` lists `gio_dep`, but `declare_dependency()` only exposes include directories.
- Dependencies/integration: effectively header-only from the visible snippet; parent code can include this directory via `liblinereader_static_dep`.
- Risks/study notes: declared but unused deps may be vestigial; no library target is built here.

## `sources/sysprof/contrib/meson.build`
- Purpose: aggregates contrib subdirectories.
- Key symbols/config: includes `eggbitset`, `elfparser`, `linereader`, and `tree`.
- Dependencies/integration: pulled from the top-level build when GLib or libsysprof features are needed.
- Risks/study notes: this file is purely structural; actual ABI/build behavior is in child Meson files.

## `sources/sysprof/contrib/tree/meson.build`
- Purpose: declares the tree header dependency wrapper.
- Key symbols/config: depends on `gio_dep` but only exports local include directories via `libtree_static_dep`.
- Dependencies/integration: used to surface OpenBSD-style tree macros to other Sysprof code.
- Risks/study notes: like linereader, this appears header-only in the visible subset.

## `sources/sysprof/contrib/tree/tree.h`
- Purpose: vendored OpenBSD macro toolkit for splay trees, classic red-black trees, and a newer typed `rb_tree` API.
- Key symbols/config: major macro families are `SPLAY_*`, `RB_*`, and `RBT_*`; generation macros emit full search/insert/remove/traversal code from caller-provided node type, field, comparator, and optional augment function.
- Dependencies/integration: header-only generic data-structure substrate; ABI comes from generated code inside includers rather than this file directly.
- Risks/study notes: macro-heavy code is powerful but hard to debug and easy to misuse if comparators/fields are inconsistent; new `RBT_*` layer depends on external `_rb_*` functions not shown here, so this header alone is not a complete implementation.

## `sources/sysprof/data/icons/meson.build`
- Purpose: installs icon assets into the freedesktop icon hierarchy.
- Key symbols/config: installs `scalable/` and `symbolic/` subdirs under `hicolor`; also installs `@APP_ID@.svg` into `scalable/apps`.
- Dependencies/integration: tied to the configured `app_id` from the top-level Meson build.
- Risks/study notes: icon naming must stay aligned with desktop/service metadata.

## `sources/sysprof/data/meson.build`
- Purpose: drives installation and localization of desktop metadata, MIME info, D-Bus service files, and icons.
- Key symbols/config: gated by `gtk` and `libsysprof`; uses `configure_file()` plus `i18n.merge_file()` for `.metainfo.xml` and `.desktop`; optional `appstreamcli validate` test; generates D-Bus service with configured `bindir`.
- Dependencies/integration: depends on `config_h`, `podir`, `app_id`, and GNOME/Meson i18n helpers; subdir to `icons` only when UI build is enabled.
- Risks/study notes: install-time metadata is feature-gated, so non-GTK or library-only builds intentionally omit desktop integration.

## `sources/sysprof/data/org.gnome.Sysprof.desktop.in.in`
- Purpose: desktop launcher template for the Sysprof GUI.
- Key symbols/config: `Exec=sysprof %u`, `TryExec=sysprof`, `Icon=@APP_ID@`, `DBusActivatable=true`, MIME handler `application/x-sysprof-capture`, and a `new-window` action using `sysprof --greeter`.
- Dependencies/integration: translated/merged during Meson build and must match installed icon name and D-Bus app ID.
- Risks/study notes: `%u` implies URI/file-style activation expectations; the action command bypasses `%u` handling and always opens the greeter.

## `sources/sysprof/data/org.gnome.Sysprof.metainfo.xml.in.in`
- Purpose: AppStream metadata template for software centers and GNOME app discovery.
- Key symbols/config: embeds `@APP_ID@`, keywords, URLs, provided binaries and D-Bus names, screenshot URL, and a visible release entry `50.0` dated `2026-03-16`.
- Dependencies/integration: configured and translated in `data/meson.build`; validated with `appstreamcli` when available.
- Risks/study notes: release metadata lags the top-level Meson project version (`51.alpha`), so packaging/version skew is already visible in-source.

## `sources/sysprof/data/org.gnome.Sysprof.service.in`
- Purpose: template for the D-Bus service activation file.
- Key symbols/config: `Name=@app_id@`, `Exec=@bindir@/sysprof --gapplication-service`.
- Dependencies/integration: generated from `data/meson.build`; relies on GTK/GApplication service mode.
- Risks/study notes: wrong `bindir` or app ID would break desktop bus activation.

## `sources/sysprof/data/sysprof-mime.xml`
- Purpose: registers Sysprof capture files with the desktop MIME database.
- Key symbols/config: defines `application/x-sysprof-capture`, `*.syscap` glob, and generic icon `org.gnome.Sysprof`.
- Dependencies/integration: installed only for GTK+libsysprof builds.
- Risks/study notes: icon name is fixed here, unlike desktop metadata which uses `@APP_ID@`; devel/nightly branding may therefore intentionally keep the stable icon identity.

## `sources/sysprof/examples/app.c`
- Purpose: example producer showing how an app can write tracing marks into a Sysprof capture via `SYSPROF_TRACE_FD`.
- Key symbols/config: `sysprof_capture_writer_new_from_env(0)`, `SYSPROF_CAPTURE_CURRENT_TIME`, repeated `sysprof_capture_writer_add_mark()` calls, `SIGPIPE` ignored for robustness, optional `sched_getcpu()` on Linux.
- Dependencies/integration: links against GLib and `libsysprof-capture`; demonstrates the public capture-writer API and expected environment contract from Sysprof.
- Risks/study notes: example intentionally exits if the env var is absent; useful study point for mark fields and time units (`nsec` for timestamps/duration).

## `sources/sysprof/examples/meson.build`
- Purpose: builds the sample tracing application.
- Key symbols/config: executable `example-app` from `app.c`; depends on `glib-2.0` and `libsysprof_capture_dep`.
- Dependencies/integration: only included when the `examples` option is enabled at top level.
- Risks/study notes: simple integration check that the static capture library is consumable by external programs.

## `sources/sysprof/help/C/legal.xml`
- Purpose: Mallard/Yelp legal notice for documentation licensing.
- Key symbols/config: documentation is CC BY-SA 4.0, but embedded example code is granted an unrestricted special exception.
- Dependencies/integration: included in the help bundle.
- Risks/study notes: separates docs licensing from code licensing, which matters for reuse of snippets.

## `sources/sysprof/help/meson.build`
- Purpose: builds/install help documentation with Yelp tooling.
- Key symbols/config: requires `itstool`; `gnome.yelp('sysprof', ...)` packages pages plus `figures/Sysprof.svg`.
- Dependencies/integration: gated by the top-level `help` option.
- Risks/study notes: build will require GNOME doc tooling when enabled.

## `sources/sysprof/meson.build`
- Purpose: top-level project configuration for Sysprof, including feature gating, dependency discovery, compiler/linker hardening, generated config, and subdir orchestration.
- Key symbols/config: project version `51.alpha`; shared SONAME major `6`; capture API version `4`; `app_id` switches on `development`; options derive `need_glib`, `need_gtk`, `need_libsysprof`; extensive `config_h` feature probes; C warnings/hardening flags; hidden/default symbol export logic.
- Dependencies/integration: imports `gnome`, `pkgconfig`, `i18n`; resolves GLib/GIO/GTK/systemd/debuginfod/polkit/libunwind deps; conditionally enters `contrib`, `src`, `data`, `po`, `help`, `examples`, `doc`; runs post-install icon/desktop cache updates.
- Risks/study notes: feature matrix is central to understanding what gets built; release builds add aggressive hardening and disable some GLib assertions, while capture/static consumers depend on this file for generated `config.h` and visibility macros.

## `sources/sysprof/meson_options.txt`
- Purpose: defines build-time feature/options surface.
- Key symbols/config: booleans for `development`, `gtk`, `install-static`, `help`, `libsysprof`, `tools`, `tests`, `examples`, `docs`; features for `polkit-agent`, `debuginfod`, `introspection`; combo `sysprofd` with `host|bundled|none`.
- Dependencies/integration: consumed heavily by the top-level Meson logic and the Flatpak manifest.
- Risks/study notes: `gtk`/`libsysprof`/`sysprofd` are the highest-impact toggles because they alter install artifacts and daemon/UI behavior.

## `sources/sysprof/org.gnome.Sysprof.Devel.json`
- Purpose: Flatpak manifest for the nightly/development Sysprof app.
- Key symbols/config: app ID `org.gnome.Sysprof.Devel`, GNOME master runtime/SDK, wide permissions (`--filesystem=host`, system bus, PolicyKit, DRI, network), cleanup rules removing static/dev artifacts, and modules for `intltool`, `polkit`, `libpanel`, `libdex`, and `sysprof`.
- Dependencies/integration: drives Flatpak builds with `-Ddevelopment=true`, `-Dgtk=true`, `-Dlibsysprof=true`, `-Dtools=true`, `-Dsysprofd=host`.
- Risks/study notes: permissions are intentionally broad for a profiler but materially expand sandbox escape/host inspection capability; manifest is pinned loosely for some git modules (`branch: main/master`), so reproducibility depends on upstream state.

## `sources/sysprof/po/POTFILES.in`
- Purpose: gettext extraction manifest for translatable sources.
- Key symbols/config: includes desktop/metainfo templates, many `src/libsysprof` and GTK UI files, CLI and daemon policy files.
- Dependencies/integration: used by gettext tooling during `po` processing.
- Risks/study notes: file comments require alphabetical ordering; omissions here silently drop strings from translation workflows.

## `sources/sysprof/po/meson.build`
- Purpose: wires gettext catalogs into the build.
- Key symbols/config: installs a `sysprof-workaround` non-installing domain first, then real `sysprof` translations only if `libsysprof` is enabled.
- Dependencies/integration: references a GNOME infrastructure issue in comment; depends on Meson `i18n`.
- Risks/study notes: conditional translation install means some stripped-down builds intentionally avoid locale payloads.

## `sources/sysprof/src/libsysprof-capture/mapped-ring-buffer.c`
- Purpose: lock-free-ish shared-memory ring buffer with double-mapped body pages for zero-copy wraparound between a reader and writer.
- Key symbols/config: `MappedRingHeader { head, tail, offset, size }`; modes `READER/WRITER/READWRITE`; `map_head_and_body_twice()` creates `[HEAD|BODY|BODY]`; constructors for reader/writer/readwrite; writer API `allocate[_with_reserve]()` + `advance()`; reader API `drain()`, `is_empty()`, `clear()`.
- Dependencies/integration: uses `memfd`/tmpfs via `sysprof_memfd_create()`, `mmap`, atomics, `_sysprof_getpagesize()`, and internal allocation helpers; built into `libsysprof-capture` as low-level transport for capture streaming.
- Risks/study notes: protocol requires 8-byte alignment and frame self-delimiting; writer spins up to 1000 ms before permanent `has_failed`; correctness assumes only one logical reader/writer progression and careful coordination if `clear()` is used.

## `sources/sysprof/src/libsysprof-capture/mapped-ring-buffer.h`
- Purpose: internal API declaration for the mapped ring buffer transport.
- Key symbols/config: opaque `MappedRingBuffer`, callback type `MappedRingBufferCallback`, hidden/internal constructors and reader/writer operations.
- Dependencies/integration: uses `SYSPROF_INTERNAL` visibility and public macro wrappers from `sysprof-macros.h`.
- Risks/study notes: not public ABI; callback contract is subtle because `length` is in/out and must be reduced to consumed bytes by the caller.

## `sources/sysprof/src/libsysprof-capture/meson.build`
- Purpose: builds the static `libsysprof-capture` library, installs headers/version header, and exposes a Meson dependency for consumers.
- Key symbols/config: static library name includes API version (`sysprof-capture-4`), sources include capture core plus `mapped-ring-buffer.c`, hidden symbol visibility, PIC enabled, optional `-Wl,-z,nodelete`, optional static installation and pkg-config generation.
- Dependencies/integration: depends on threads; exports `libsysprof_capture_dep` with `link_whole`; conditionally enters tests subdir.
- Risks/study notes: designed for embedding as a static library from tooling, which explains the separate API version policy and hidden-visibility build.

## `sources/sysprof/src/libsysprof-capture/sysprof-address-fallback.h`
- Purpose: non-Linux fallback definitions for perf context sentinel addresses.
- Key symbols/config: defines `PERF_CONTEXT_*` negative constants matching Linux perf conventions.
- Dependencies/integration: included by `sysprof-address.c` when `<linux/perf_event.h>` is unavailable.
- Risks/study notes: preserves ABI/logic portability for capture consumers on non-Linux platforms, but only for symbolic interpretation, not actual perf collection.

## `sources/sysprof/src/libsysprof-capture/sysprof-address.c`
- Purpose: maps sentinel perf addresses to `SysprofAddressContext` enum values and human-readable labels.
- Key symbols/config: `sysprof_address_is_context_switch()` checks for hypervisor/kernel/user/guest markers; `sysprof_address_context_to_string()` returns banner-like strings.
- Dependencies/integration: Linux perf header or fallback constants; used by higher-level code interpreting sampled stacks and context-switch boundaries.
- Risks/study notes: only special sentinel values are recognized; everything else is treated as a normal address.

## `sources/sysprof/src/libsysprof-capture/sysprof-address.h`
- Purpose: public address/context API for capture consumers.
- Key symbols/config: `typedef uint64_t SysprofAddress`; `SysprofAddressContext` enum; exported helpers for context detection/stringification; inline `sysprof_address_compare()`.
- Dependencies/integration: uses public Sysprof visibility/version macros; compile-time assert ensures address type can hold a pointer.
- Risks/study notes: public ABI surface, so enum/value stability matters; GI scanner exclusions avoid exposing internal inline/assert details.

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-condition.c`
- Purpose: implements a small reference-counted predicate AST for filtering capture frames.
- Key symbols/config: internal node types include `AND`, `OR`, type/time/pid/counter/file predicates; `sysprof_capture_condition_match()` dispatches by frame type and contents; constructors deep-copy input arrays/strings and return `NULL` on allocation failure.
- Dependencies/integration: depends on capture frame structs from `sysprof-capture-types.h` and is consumed by `SysprofCaptureCursor`.
- Risks/study notes: matching is linear over lists/counters and not indexed; one bug-worthy detail is `new_where_type_in()` returns `NULL` on allocation failure without freeing `self`, unlike some other constructors.

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-condition.h`
- Purpose: public API for building and using capture filter conditions.
- Key symbols/config: exported ref/unref/copy plus constructors for logical composition and predicates over types, time ranges, pids, counters, and file paths.
- Dependencies/integration: forms the query vocabulary consumed by `SysprofCaptureCursor`.
- Risks/study notes: API is intentionally simple and immutable-by-construction from the caller’s perspective.

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-cursor.c`
- Purpose: iterates capture frames through a reader and optional OR-list of conditions, invoking a callback for matches.
- Key symbols/config: `SysprofCaptureCursor` holds a copied reader, dynamic condition array, and a `reversed` bit; `foreach()` peeks frame type, dispatches to specific reader methods, skips unknown frames, then applies conditions.
- Dependencies/integration: built directly atop `SysprofCaptureReader` and `SysprofCaptureCondition`; callback signature controls early termination.
- Risks/study notes: `reversed` is toggled by `sysprof_capture_cursor_reverse()` but unused in visible iteration logic, suggesting incomplete or external behavior; adding conditions uses `_sysprof_reallocarray()` and aborts on ENOMEM via `assert`.

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-cursor.h`
- Purpose: public API for cursor-based capture traversal.
- Key symbols/config: defines `SysprofCaptureCursorCallback`, constructors/refcount ops, `foreach`, `reset`, `reverse`, `add_condition`, and reader access.
- Dependencies/integration: pairs with the condition API to provide a high-level frame iteration layer over capture files.
- Risks/study notes: callback comment correctly states `%TRUE` continues and `%FALSE` stops; callers should not expect random access, only sequential filtered traversal.

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-reader.c`
- Purpose: core parser/iterator for Sysprof capture files, handling header validation, buffered positioned reads, endian conversion, typed frame decoding, file extraction, and reader copying.
- Key symbols/config: `SysprofCaptureReader` stores fd, aligned buffer, parse position, byte order, cached header/end-time/stat/file list; `sysprof_capture_reader_ensure_space_for()` keeps enough aligned bytes buffered; per-frame `read_*` functions validate type/length/null terminators and bswap fields as needed; helper APIs include `peek_*`, `skip`, `splice`, `save_as`, `list_files`, `find_file`, and JIT map iterator helpers.
- Dependencies/integration: depends on internal I/O helpers (`_sysprof_pread`, `_sysprof_sendfile`, `_sysprof_write`), frame type definitions, and writer APIs for splicing; this is the main deserialization layer used by cursors and other higher-level consumers.
- Risks/study notes: robustness relies on defensive length/alignment checks against malformed files, but some paths mutate buffered frame contents in place during byte-swapping; `list_files()` caches and duplicates names after scanning from the current reader position, so callers should understand/reset cursor state if they need full-file traversal again.
