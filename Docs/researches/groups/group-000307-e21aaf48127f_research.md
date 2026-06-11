## `sources/binutils-gdb/gdb/filename-seen-cache.h`
- Purpose: tiny non-owning cache for deduplicating file names already encountered by GDB code.
- Key symbols: `filename_seen_cache::seen` inserts `const char *` and returns `true` if it was already present; `clear` resets state; copy/assign is disabled.
- Dependencies: `gdb::unordered_set`, plus `filename_hash`/`filename_eq` from `filenames.h`, so equality is path-semantic rather than raw pointer identity.
- Integration role: reusable helper where callers stream filenames and only need first-seen/seen-before behavior.
- Risk/study note: storage is non-owning; lifetime of `file` strings must outlive cache usage or the set will hold dangling pointers.

## `sources/binutils-gdb/gdb/filesystem.c`
- Purpose: implements target-side filesystem-kind selection and CLI plumbing for `set/show target-file-system-kind`.
- Key symbols: `file_system_kind_{auto,unix,dos_based}`, global `target_file_system_kind`, `effective_target_file_system_kind`, and `target_lbasename`.
- Dependencies: target architecture probe via `gdbarch_has_dos_based_file_system (current_inferior ()->arch ())`; basename helpers `dos_lbasename`/`unix_lbasename`; CLI registration via `add_setshow_enum_cmd`.
- Integration role: centralizes how GDB interprets target-reported paths, especially absolute-path and separator semantics for remote/shared-library/source paths.
- Risk/study note: comparisons use pointer identity against the canonical string constants, so callers must use the exported constants rather than equivalent heap strings.

## `sources/binutils-gdb/gdb/filesystem.h`
- Purpose: public interface for target filesystem semantics independent of host filesystem rules.
- Key symbols: exported kind strings, global `target_file_system_kind`, macros `IS_TARGET_DIR_SEPARATOR`, `IS_TARGET_ABSOLUTE_PATH`, `HAS_TARGET_DRIVE_SPEC`, plus `target_lbasename` and `effective_target_file_system_kind`.
- Dependencies: relies on host-independent filename macros like `IS_DOS_DIR_SEPARATOR` and `IS_UNIX_ABSOLUTE_PATH`.
- Integration role: lets path-handling code ask “what would the target OS mean?” without hardcoding Unix vs DOS behavior.
- Risk/study note: macros also key off pointer equality to `file_system_kind_dos_based`; passing non-canonical string values would silently select Unix behavior.

## `sources/binutils-gdb/gdb/find-memory-region.h`
- Purpose: defines the callback shape used when iterating discovered memory regions.
- Key symbols: `find_memory_region_ftype`, a `gdb::function_view<bool (...)>` over region metadata.
- Dependencies: `CORE_ADDR` and `gdbsupport/function-view.h`.
- Integration role: lightweight non-owning callable adapter for memory-region walkers; avoids template proliferation and heap-owning function wrappers.
- Risk/study note: `function_view` is non-owning, so bound callable lifetime must exceed the call site using this alias.

## `sources/binutils-gdb/gdb/findcmd.c`
- Purpose: implements the CLI `find` command for searching inferior memory for byte patterns.
- Key symbols: `put_bits` serializes integer values in target byte order; `parse_find_args` parses `/b|h|w|g`, `/MAX-COUNT`, address range, and expressions into a byte pattern; `find_command` drives repeated `target_search_memory`.
- Dependencies: expression parsing/evaluation (`parse_to_comma_and_eval`, `value_as_*`), target endianness from `gdbarch_byte_order`, memory search via `target_search_memory`, convenience vars via `lookup_internalvar`.
- Integration role: user-facing memory search command; updates `$_` with last match and `$numfound` with total hits.
- Risks: parsing uses `atoi` for max count despite `ULONGEST` storage; `/b` path pushes `LONGEST` into a byte vector without explicit range checking; overlapping matches are allowed because next search resumes one byte after the prior match.
- Study note: without an explicit size suffix, expression contents are taken from typed value bytes, so C literals/strings search for target-typed encodings, including trailing `'\0'` for string literals.

## `sources/binutils-gdb/gdb/findvar.c`
- Purpose: core variable/register value materialization layer for frames, symbols, pointers, and register-backed values.
- Key symbols: `value_of_register{,_lazy}`, pointer/address conversion helpers, `symbol_read_needs`, `get_hosting_frame`, `language_defn::read_var_value`, `value_from_register`, `address_from_register`.
- Dependencies: deep coupling to frame unwinding, symbol location classes (`LOC_*`), dynamic type resolution, overlays, TLS translation, minimal symbols, register architecture hooks, and user registers.
- Integration role: this is the bridge from symbolic debug info to actual bytes/values, deciding whether to read memory, registers, computed symbols, constants, TLS, or optimized-out placeholders.
- Risks: behavior depends heavily on accurate `loc_class`, block info, static links, and gdbarch hooks; fallbacks for nested scopes and old compilers are heuristic and can select the wrong frame; register conversion paths may mark bytes optimized/unavailable rather than throwing immediately.
- Study note: the `read_var_value` switch is the main map from symbol storage class to concrete retrieval strategy, and `get_hosting_frame` is the key nested-function scope resolver.

## `sources/binutils-gdb/gdb/finish-thread-state.h`
- Purpose: RAII wrapper to ensure `finish_thread_state` runs on scope exit.
- Key symbols: `detail::scoped_finish_thread_state_policy` and alias `scoped_finish_thread_state`.
- Dependencies: `scope_exit_base`, `target_ops_ref` lifetime management, `process_stratum_target`, `finish_thread_state`, `gdb::checked_static_cast`.
- Integration role: protects thread-state cleanup across multi-exit control flow and exceptions while keeping target object alive through a reference.
- Risk/study note: constructor tolerates `nullptr` target, but `on_exit` unconditionally casts the stored reference result; correct use assumes either a valid process target or prior `release()`.

## `sources/binutils-gdb/gdb/fork-child.c`
- Purpose: Unix inferior startup support around fork/vfork, tty/session setup, startup state tracking, and related CLI settings.
- Key symbols: `exec_wrapper`, `get_exec_wrapper`, `gdb_flush_out_err`, `prefork_hook`, `postfork_hook`, `postfork_child_hook`, `gdb_startup_inferior`, and CLI handlers for `exec-wrapper`/`startup-with-shell`.
- Dependencies: inferior/thread state, tty/session helpers (`new_tty_*`, `create_tty_session`, `gdb_setpgid`), nat `startup_inferior`, UI globals, and thread internal-state APIs.
- Integration role: coordinates debugger-side state around process creation so GDB can launch and attach to the freshly forked inferior reliably.
- Risks: `saved_ui` is a single global and assumes properly paired prefork/postfork flow; child-side code mutates process group/session and current UI early; stale startup state would be dangerous, hence `scoped_restore` around `inf->starting_up`.
- Study note: `gdb_startup_inferior` immediately marks all threads internally stopped after low-level startup, which matters for later scheduler/state assumptions.

## `sources/binutils-gdb/gdb/frame-base.c`
- Purpose: registry and dispatch for high-level frame-base providers used to compute frame, locals, and args base addresses.
- Key symbols: `default_frame_base`, per-`gdbarch` `frame_base_table`, `frame_base_append_sniffer`, `frame_base_set_default`, `frame_base_find_by_frame`.
- Dependencies: `frame.h`, `gdbarch` registry storage, `GDBARCH_OBSTACK_ZALLOC`.
- Integration role: architecture/debug-info specific code can register sniffers that choose the appropriate `frame_base` implementation for a frame.
- Risks: default implementation just calls `get_frame_base`, explicitly described as legacy/sigh-worthy; if no better provider is installed, locals/args addressing may be only approximate.
- Study note: low-level unwinder choice and high-level base choice are separate systems; this file governs only the latter.

## `sources/binutils-gdb/gdb/frame-base.h`
- Purpose: public contract for frame-base providers.
- Key symbols: callback typedefs `frame_this_{base,locals,args}_ftype`, `struct frame_base`, `frame_base_sniffer_ftype`, and registration APIs.
- Dependencies: frame objects, `CORE_ADDR`, `frame_unwind`.
- Integration role: lets debug-info-specific code define how to compute generic frame base, locals base, and args base, optionally sharing a low-level unwinder implementation.
- Risk/study note: comments make clear “base” is debug-format dependent and not the same concept as a frame ID’s stack address.

## `sources/binutils-gdb/gdb/frame-id.h`
- Purpose: defines the persistent identity object GDB uses to relocate frames across cache invalidations.
- Key symbols: `frame_id_stack_status`, `struct frame_id` fields (`stack_addr`, `code_addr`, `special_addr`, flags, `user_created_p`, `artificial_depth`), `to_string`, equality operators, `null_frame_id`, `outer_frame_id`, `is_sentinel_frame_id`.
- Dependencies: `CORE_ADDR`, string support, bitfield macros.
- Integration role: frame cache, unwinder cycle detection, selected-frame restoration, and artificial frame handling all depend on this structure’s semantics.
- Risks: equality intentionally treats missing code/special addresses as wildcards; this is powerful but can hide ambiguity if producers under-specify IDs.
- Study note: `FID_STACK_OUTER` and `FID_STACK_SENTINEL` are distinct states; outermost real/inlined frames are not represented as ordinary valid stack addresses.

## `sources/binutils-gdb/gdb/frame-unwind.c`
- Purpose: implements frame unwinder registration, selection, helper constructors for unwound register values, and maintenance CLI for enabling/disabling unwinders.
- Key symbols: `standard_unwinders`, per-`gdbarch` unwinder table, `frame_unwind_{prepend,append}_unwinder`, `frame_unwind_find_by_frame`, helper constructors like `frame_unwind_got_memory`, and maintenance commands under `maint frame-unwinder`.
- Dependencies: frame core, target-provided unwinders, dummy/inline/tailcall unwinders, gdbarch, CLI option processing, frame cache reinit.
- Integration role: this is the unwinder dispatcher. It decides which unwinder claims a frame and provides tooling to inspect or override that decision during debugging or tests.
- Risks: sniffer exceptions are partially swallowed only for `NOT_AVAILABLE_ERROR`; disabled unwinders can turn missing-unwinder situations into user-visible errors; ordering is critical, especially tailcall before inline.
- Study note: prepend inserts after the fixed standard unwinders, not at vector index 0, preserving mandatory priority of dummy/tailcall/inline handlers.

## `sources/binutils-gdb/gdb/frame-unwind.h`
- Purpose: public interface for building frame unwinders and representing unwinder behavior.
- Key symbols: callback typedefs for sniffing, stop reason, frame ID, previous register, cache deallocation, previous architecture; `frame_unwind_class`; abstract class `frame_unwind`; compatibility wrapper `frame_unwind_legacy`; helper constructors `frame_unwind_got_*`.
- Dependencies: `frame.h`, `value`, `gdbarch`, `frame_data`.
- Integration role: architecture code, debug-info unwinders, and extension unwinders implement/instantiate these APIs to plug into the frame system.
- Risk/study note: `m_enabled` is mutable and runtime-toggled; selection logic depends on callers honoring sniff/cache rules documented here, especially not initializing cache on non-match.

## `sources/binutils-gdb/gdb/frame.c`
- Purpose: central frame-cache, frame-chain, unwinding, selected-frame, frame-ID, and frame-access implementation.
- Key symbols: `frame_info`, sentinel frame management, `frame_stash`, `get_current_frame`, `reinit_frame_cache`, `get_prev_frame{,_always}`, `compute_frame_id`, `frame_find_by_id`, register unwind/read/write helpers, `select_frame`, `get_frame_*`, `frame_follow_static_link`, stop-reason reporting, and maintenance `frame-id`.
- Dependencies: nearly every debugging subsystem: target memory/registers, unwinders, frame-base, symbols, language mode, threads, traceframes, dummy/inline/tailcall/sentinel frames, UI/CLI, obstack allocation, observers.
- Integration role: this is the backbone of GDB stack inspection. It lazily builds the frame chain, caches identities and unwind results, mediates selected/current frame semantics, and exposes higher-level queries like PC/function/SAL/base/register access.
- Risks: correctness depends on subtle cache invalidation, frame-ID stability, unwinder ordering, and cycle detection; many safeguards are heuristic (`inside_main_func`, zero-PC stop, saved-PC location check, `frame_id_inner` sanity checks) and can reject exotic but valid stacks.
- Study notes: `frame_info_ptr` is a reinflating smart wrapper designed specifically for frame-cache invalidation; `frame_stash` avoids O(n^2) frame lookups; inline and tailcall frames get special handling throughout to avoid false cycle detection and wrong caller semantics.

## `sources/binutils-gdb/gdb/frame.h`
- Purpose: public API and core terminology for frame objects, frame IDs, frame navigation, register/memory access, printing, and backtrace settings.
- Key symbols: naming conventions, `scoped_restore_selected_frame`, `frame_type`, `frame_info_ptr`, frame construction/query APIs, unwind stop reasons, register/memory helpers, frame printing settings, `set_backtrace_options`.
- Dependencies: CLI options, frame-id, intrusive list support, language and symbol-related forward declarations.
- Integration role: canonical header for most stack-related operations inside GDB; other subsystems consume this rather than touching `frame.c` internals.
- Risks: API surface is large and mixes modern and deprecated entry points; comments explicitly warn about historical hacks around selected-frame globals and unsafe mutation helpers like `put_frame_register`.
- Study note: the header documentation is unusually valuable here because it spells out intended semantics for prefixes like `get_frame_*` vs `frame_unwind_*` vs `frame_unwind_caller_*`.

## `sources/binutils-gdb/gdb/frv-linux-tdep.c`
- Purpose: FR-V GNU/Linux target support for signal trampolines, core-file regsets, and OSABI registration.
- Key symbols: `frv_linux_pc_in_sigtramp`, `frv_linux_sigcontext_reg_addr`, sigtramp `frame_unwind_legacy`, greg/fpreg regset maps, `frv_linux_supply_gregset`, `frv_linux_iterate_over_regset_sections`, `frv_linux_init_abi`, `frv_linux_elf_osabi_sniffer`.
- Dependencies: FR-V register numbering/types, Linux ABI helpers, traditional frame cache, ELF headers/flags, regset infrastructure, frame unwinder registration.
- Integration role: supplies FR-V-specific unwinding for Linux signal frames and teaches GDB how to map FR-V Linux core-file note sections into the register cache.
- Risks: sigtramp decoding depends on exact instruction patterns and hardcoded kernel-structure offsets derived from historical kernel headers; comments note the sigtramp frame ID currently uses current PC instead of trampoline start, which is acknowledged broken.
- Study note: the gregset intentionally includes FDPIC loadmap addresses beyond the kernel’s nominal `ELF_NGREG`, matching BFD’s prstatus extraction behavior.
