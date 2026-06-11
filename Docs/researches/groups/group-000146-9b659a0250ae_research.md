## `sources/binutils-gdb/bfd/peicode.h`

- Purpose: shared implementation layer for BFD PE/PEI backends. It handles COFF/PE header swapping, PE object initialization, PE-specific private-data hooks, Microsoft Import Library Format (ILF/LINK6) decoding, and PE build-id extraction.
- Important symbols/configuration: `pe_saved_coff_bfd_*` wrappers preserve existing COFF hooks while interposing PE behavior; `pe_mkobject` and `pe_mkobject_hook` allocate/populate `pe_data_type`; `coff_swap_*` functions convert external PE/COFF records into BFD internal structs; `pe_bfd_object_p` is the main format probe; `pe_ILF_vars`, `pe_ILF_build_a_bfd`, `pe_ILF_object_p`, and `pe_ILF_cleanup` synthesize an in-memory BFD from an import-library member; `jtab[]` encodes per-architecture import trampolines; macro selection around `COFF_IMAGE_WITH_PE`, `COFF_WITH_pex64`, `COFF_WITH_peAArch64`, `COFF_WITH_pep`, etc. changes structure layout and swap/output routines.
- Dependencies: `libpei.h`, generic COFF/BFD infrastructure, backend macros like `H_GET_*`, `H_PUT_*`, `GET_SCNHDR_*`, relocation/type macros, `bfd_in_memory`, and PE optional-header/debug-directory helpers such as `_bfd_XXi_swap_debugdir_in` and `_bfd_XXi_slurp_codeview_record`.
- Integration role: this header is meant to be compiled into multiple PE-family backends via macro specialization. It is not just declarations; it contributes substantial backend logic, including object probing, symbol-table setup for GDB, section normalization, import-library materialization, and PE debug/build-id plumbing.
- Risks: very macro-driven and architecture-conditional; incorrect compile-time defines can silently change ABI behavior. The ILF path relies on manual size formulas and pointer bumping inside one big allocation, so off-by-one/alignment errors are high-impact. `source_dll` is temporarily modified in place to strip `.dll`. Section-header normalization silently rewrites suspicious values (`SectionAlignment`, `FileAlignment`, `s_size` vs `s_paddr`), which improves robustness but can hide malformed input. Several architectures intentionally emit trap stubs instead of real import trampolines.
- Study notes: follow the control flow `pe_bfd_object_p -> coff_real_object_p` for normal PE/PEI inputs, and `pe_bfd_object_p -> pe_ILF_object_p -> pe_ILF_build_a_bfd` for import libraries. The ILF builder is effectively a miniature object-file synthesizer and is the densest logic in this file.

## `sources/binutils-gdb/bfd/plugin.c`

- Purpose: BFD plugin target and runtime loader for linker plugins, primarily LTO/IR flows. It lets external plugins claim files, provide symbol tables, and expose IR objects as synthetic BFD objects.
- Important symbols/configuration: `plugin_list_entry` stores per-plugin handlers (`claim_file`, `claim_file_v2`, `all_symbols_read`, `cleanup_handler`, `has_symbol_type`); `plugin_data_struct` stores plugin-provided symbols plus extracted “object only” symbols; `bfd_plugin_open_input` exposes stable file descriptors/offsets to plugins; `try_load_plugin`, `build_plugin_list`, and `load_plugin` manage plugin discovery/loading; `bfd_plugin_object_p` is the format probe; `bfd_plugin_canonicalize_symtab` fabricates BFD symbols; `plugin_vec` registers the pseudo-target.
- Dependencies: dynamic loading via `dlopen`/`dlsym` or Windows shims, `plugin-api.h`, `plugin.h`, `libbfd.h`, `libiberty` helpers like `make_relative_prefix` and `concat`, filesystem APIs, and BFD allocation/symbol helpers. It also depends on archive semantics (`thin` vs normal archives) and LTO-specific concepts like `bfd_extract_object_only_section`.
- Integration role: this file bridges linker plugins into BFD by translating plugin callbacks into a BFD object model. Claimed files become `plugin`-target BFDs with synthetic sections/symbols, letting the rest of binutils treat IR inputs as if they were ordinary objects during symbol resolution and link planning.
- Risks: global state (`plugin_list`, `current_plugin`, `plugin_name`, `has_plugin_list`) is process-wide and not thread-safe. Plugin hooks are cached in global structs and reused per load attempt, so correctness depends on serialized plugin use. File-descriptor management is subtle, especially for archive members and descriptor exhaustion. Synthetic section assignment is heuristic (`text`/`data`/`bss`/`common`) and can lose fidelity versus real object layout. Many backend operations are intentionally unsupported and guarded by `BFD_ASSERT (0)`, so misuse outside the expected linker-plugin path will abort.
- Study notes: the key flow is `bfd_plugin_object_p -> load_plugin/try_load_plugin -> claim_file -> add_symbols -> bfd_plugin_canonicalize_symtab`. Also study `bfd_plugin_get_symbols_in_object_only`, which merges plugin symbols with symbols recovered from an extracted native-object section in mixed LTO objects.

## `sources/binutils-gdb/bfd/plugin.h`

- Purpose: public/internal header for BFD plugin support, exposing the minimal API used by the rest of BFD/binutils to configure plugin loading, query plugin-target status, and register alternate `object_p` handlers.
- Important symbols/configuration: gated entirely by `BFD_SUPPORTS_PLUGINS`; exported functions include `bfd_plugin_set_program_name`, `bfd_plugin_open_input`, `bfd_plugin_set_plugin`, `bfd_link_plugin_object_p`, `register_ld_plugin_object_p`, and `bfd_plugin_close_file_descriptor`; inline helpers `bfd_plugin_vec()` and `bfd_plugin_target_p()` expose the `plugin` pseudo-target.
- Dependencies: BFD core types (`bfd`, `bfd_target`, `bfd_cleanup`) and `struct ld_plugin_input_file`. The disabled branch provides no-op stubs, preserving call sites without extra `#ifdef`s elsewhere.
- Integration role: this is the compile-time seam between plugin-aware and plugin-free builds. Callers can always include it; behavior collapses to stubs when plugin support is off.
- Risks: the header surface is intentionally thin, so most semantics live in `plugin.c`; callers must not assume plugin support unless `bfd_plugin_vec()` is non-NULL / stubs are active. The `register_ld_plugin_object_p` hook can replace normal plugin probing, so call ordering matters.
- Study notes: treat this as the dispatch contract for the plugin backend rather than as a source of logic. The `#if BFD_SUPPORTS_PLUGINS` split is the main thing to remember.

## `sources/binutils-gdb/bfd/po/BLD-POTFILES.in`

- Purpose: gettext extraction manifest for generated/build-time BFD sources whose translatable strings should be included in the `.pot` catalog.
- Important symbols/configuration: plain newline-delimited file list including generated PE/ELF sources such as `peigen.c`, `pepigen.c`, `pex64igen.c`, and `pe-*-igen.c`, plus `bfdver.h` and `targmatch.h`.
- Dependencies: gettext/po tooling during the localization build; the listed files must exist in the build tree when message extraction runs.
- Integration role: complements `SRC-POTFILES.in` by covering files produced or staged during the build rather than only checked-in source files. This ensures runtime/backend diagnostics from generated code are translatable.
- Risks: if generated files change names or new generated sources gain user-facing strings but are not listed here, translations will silently miss those messages. Conversely, stale entries can break extraction or produce noisy tooling failures.
- Study notes: this is configuration, not executable code. Its significance is in localization coverage for backend diagnostics, especially generated PE-family code.

## `sources/binutils-gdb/bfd/po/SRC-POTFILES.in`

- Purpose: master gettext extraction manifest for checked-in BFD sources containing translatable strings.
- Important symbols/configuration: exhaustive path list spanning object formats, CPU backends, ELF/COFF/Mach-O/PE implementations, support code, and headers like `peicode.h`, `plugin.c`, and `plugin.h`.
- Dependencies: gettext extraction tooling and the source-tree layout. The manifest assumes paths relative to the `bfd` source directory.
- Integration role: localization infrastructure uses this file to build message catalogs from BFD’s source diagnostics and status text. Because headers like `peicode.h` are included, translatable strings embedded in macro-generated backend code are still captured.
- Risks: coverage drift is the main issue. Missing entries mean untranslated diagnostics; obsolete entries can fail extraction or add maintenance noise. Because this list is large and manually maintained, regressions are easy when new backends or files are added.
- Study notes: this file is a map of message-bearing source, and it also gives a rough inventory of backend surface area. It is useful for locating where user-visible diagnostics originate.

## `sources/binutils-gdb/bfd/ppcboot.c`

- Purpose: BFD backend for PPCBug/PowerPC boot-record images. It supports reading and writing this specialized boot format, mostly as an `objcopy` output target for raw bootable images.
- Important symbols/configuration: packed on-disk structs `ppcboot_location_t`, `ppcboot_partition_t`, and `ppcboot_hdr_t`; runtime state `ppcboot_data_t`; `ppcboot_mkobject`, `ppcboot_object_p`, `ppcboot_get_section_contents`, `ppcboot_canonicalize_symtab`, `ppcboot_set_section_contents`, and `ppcboot_bfd_print_private_bfd_data`; target descriptor `powerpc_boot_vec`. The format uses big-endian data but little-endian headers.
- Dependencies: BFD generic helpers, `safe-ctype.h` for symbol-name sanitization, and target/jump-table macros. Section contents writing delegates to `_bfd_generic_set_section_contents`.
- Integration role: exposes a dedicated `ppcboot` target in BFD. On input it validates a 1024-byte header and presents the payload as a single `.data` section plus three synthetic symbols (`start`, `end`, `size`). On output it maps section VMAs to file offsets and prepends a PPCBug header.
- Risks: format detection is permissive once the target is explicitly chosen; it only performs basic structural checks. `mangle_name` embeds the source filename into symbol names and normalizes non-alnum characters, which may produce collisions. Output layout depends on lowest section VMA, so odd VMA choices can change file offsets unexpectedly. The packed header and mixed-endian handling are easy places for portability bugs.
- Study notes: the backend is intentionally minimal. The most relevant behavior is the single-section model plus the special use of section VMAs/file positions when writing boot images.

## `sources/binutils-gdb/bfd/ptrace-core.c`

- Purpose: BFD core-file backend for systems whose crash dumps begin with a `struct ptrace_user` image and identify themselves with `_BCS_PTRACE_MAGIC` / `_BCS_PTRACE_REV`.
- Important symbols/configuration: `trad_core_struct` stores `.data`, `.stack`, `.reg` sections plus the raw `ptrace_user`; macros `core_upage`, `core_datasec`, `core_stacksec`, `core_regsec`; main probe `ptrace_unix_core_file_p`; accessors `ptrace_unix_core_file_failing_command` and `ptrace_unix_core_file_failing_signal`; target descriptor `core_ptrace_vec`. The whole file is gated by `PTRACE_CORE`.
- Dependencies: system headers for `ptrace_user`, signal handling, stack constants like `USRSTACK`, and generic core-file helpers. Byte-swap operations are deliberately unimplemented and routed to `abort()` via `swap_abort`.
- Integration role: when enabled, this backend maps a native ptrace-based core dump into three BFD sections and exposes failing command/signal metadata for debugger/core consumers. It plugs into the BFD core-file jump tables but does not support writing, linking, symbols, or endianness conversion.
- Risks: highly platform-specific and trusts fields from the on-disk `ptrace_user` for section sizes, addresses, and file offsets. There is essentially no bounds validation beyond the initial structure read. Any path that tries generic byte-swapping aborts immediately. The target name is `"trad-core"`, so distinguishing it from other traditional core backends requires following compile-time registration rather than just the string.
- Study notes: focus on the section synthesis from `u.pt_*` fields and the deliberate minimalism: this backend is a thin adapter around a native kernel/user-struct layout, not a portable core format parser.
