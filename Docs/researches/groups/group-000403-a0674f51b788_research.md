## `sources/binutils-gdb/gdb/windows-tdep.c`
- Purpose: Windows/Cygwin target glue for GDB ABI setup, synthetic Windows types, TIB/TEB inspection, shared-library XML reporting, signal-number mapping, PE import scanning for `cygwin1.dll`, Windows core module parsing, and a Cygwin signal-wrapper unwinder.
- Important symbols: `windows_get_tlb_type` builds/caches synthetic `tib`, `peb`, `peb_ldr_data`, `unicode_string`, and process-parameter types per `gdbarch`; `windows_get_siginfo_type` synthesizes `EXCEPTION_RECORD` with human-readable enums; `tlb_make_value` exposes lazy convenience var `$_tlb`; `display_one_tib`/`display_tib` back `info w32 tib`; `windows_xfer_shared_library` emits `<library>` XML using PE `.text` offset; `is_linked_with_cygwin_dll` parses `.idata` import descriptors directly.
- Dependencies/integration: heavily tied to `gdbarch`, target memory access (`target_get_tib_address`, `target_read`), PE/BFD helpers, solib machinery, internal convenience variables, and frame unwinding. `windows_init_abi[_common]` installs wide-char settings, DOS-path semantics, solib ops, siginfo typing, and signal-number translators.
- Risks: much logic depends on hard-coded Windows structure layouts/offsets and pointer width assumptions; PE import parsing trusts raw on-disk layout enough to warn-and-bail on inconsistencies; `cygwin_sigwrapper_frame_analyze` uses byte-pattern matching, so compiler/codegen drift can break unwinding.
- Study notes: this file is the main Windows target-dependence hub; the most reusable ideas are per-arch synthetic type caching, XML library list generation, and the separation between Windows vs. Cygwin signal semantics.

## `sources/binutils-gdb/gdb/windows-tdep.h`
- Purpose: public declarations for the Windows target-dependent helpers implemented in `windows-tdep.c`.
- Important symbols: exported `init_w32_command_list`, ABI initializers `windows_init_abi`/`cygwin_init_abi`, shared-library/core XML helpers, `windows_core_pid_to_str`, `is_linked_with_cygwin_dll`, and class `cygwin_sigwrapper_frame_unwind`.
- Dependencies/integration: consumers include Windows nat targets, OSABI setup code, and architecture-specific Cygwin unwinders. The unwinder API is expressed via `frame_unwind`.
- Risks: the header exposes pattern-driven unwinder construction, so callers must supply correct architecture-specific instruction patterns.
- Study notes: this file is mostly contract surface; read it with `windows-tdep.c` to understand which helpers are intended for reuse across Windows ports.

## `sources/binutils-gdb/gdb/x86-bsd-nat.c`
- Purpose: native x86/*BSD hardware debug-register support built on `ptrace`.
- Important symbols: `gdb_ptrace` abstracts NetBSD-vs-other ptrace calling conventions; `x86bsd_dr_get`/`x86bsd_dr_set` read/write `struct dbreg`; `INIT_GDB_FILE` wires the generic `x86_dr_low` callbacks and sets debug-register width to `sizeof(void *)`.
- Dependencies/integration: plugs into generic x86 watchpoint/breakpoint code from `x86-nat.c`; uses `current_inferior()->non_exited_threads()` to broadcast DR updates across threads.
- Risks: reserved DR7 bits are masked manually before `PT_SETDBREGS`; if kernel ABI changes, writes may fail. All debug-register state is live-kernel state, with no extra validation beyond ptrace errors.
- Study notes: this is a thin OS shim; the actual policy lives in the generic x86 debug-register layer.

## `sources/binutils-gdb/gdb/x86-bsd-nat.h`
- Purpose: template mixin for *BSD x86 nat targets.
- Important symbols: `x86bsd_nat_target<BaseTarget>` overrides `mourn_inferior` to call `x86_cleanup_dregs()` when `HAVE_PT_GETDBREGS` is enabled; otherwise it degenerates to a pass-through base class.
- Dependencies/integration: composes `x86_nat_target` behavior with a concrete BSD nat target such as FreeBSD.
- Risks: cleanup only exists behind `HAVE_PT_GETDBREGS`; behavior differs at compile time.
- Study notes: this header shows the intended layering: OS target base first, x86 debug-register support second.

## `sources/binutils-gdb/gdb/x86-fbsd-nat.c`
- Purpose: FreeBSD-specific x86 nat extensions beyond generic BSD support.
- Important symbols: `low_new_fork` copies the parent debug-register mirror into the child because the kernel clears hardware break/watchpoints across `fork`; `probe_xsave_layout` queries `PT_GETXSTATE_INFO` once and derives `x86_xsave_layout`.
- Dependencies/integration: uses generic x86 debug-register mirror helpers and optional xstate layout code from `nat/x86-xstate.h`.
- Risks: fork handling assumes GDB core will later remove inherited break/watchpoints; if mirror state diverges from kernel state, cleanup behavior can be surprising.
- Study notes: this file mainly exists to reconcile FreeBSD kernel behavior with GDB core assumptions.

## `sources/binutils-gdb/gdb/x86-fbsd-nat.h`
- Purpose: FreeBSD x86 nat target class declaration.
- Important symbols: `x86_fbsd_nat_target` inherits from `x86bsd_nat_target<fbsd_nat_target>`, advertises `supports_stopped_by_hw_breakpoint()`, overrides `low_new_fork`, and optionally exposes `fetch_x86_xsave_layout`.
- Dependencies/integration: part of FreeBSD nat target specialization; xsave support is compile-time gated on `PT_GETXSTATE_INFO`.
- Risks: xsave probing is stateful (`m_xsave_probed`) and depends on proper target lifecycle initialization.
- Study notes: compact example of how platform nat targets layer optional CPU-feature discovery on top of generic x86 machinery.

## `sources/binutils-gdb/gdb/x86-gnu-nat.c`
- Purpose: GNU Hurd/Mach native register and debug-register backend for x86 and x86-64.
- Important symbols: register-offset tables map GDB regnums onto Mach `i386_thread_state`; `x86_gnu_nat_target::fetch_registers`/`store_registers` bridge Mach thread state and `regcache`; `fetch_fpregs`/`store_fpregs` use `i387_*_fsave`; debug-register helpers use `i386_DEBUG_STATE`.
- Dependencies/integration: depends on Hurd thread/proc abstractions (`proc_get_state`, `inf_update_procs`, `inf_tid_to_thread`), Mach `thread_get_state`/`thread_set_state`, and generic x86 debug-register callbacks wired in `INIT_GDB_FILE`.
- Risks: `store_registers` contains a suspicious `memcpy(...)` in the “register changed after abort” check where a comparison is expected; as written, that condition will be truthy whenever reached, so the warning/update path looks unreliable. T-bit preservation is manual and easy to mishandle.
- Study notes: this is the most stateful x86 nat backend in the set because thread enumeration and register access go through Hurd/Mach layers rather than ptrace.

## `sources/binutils-gdb/gdb/x86-linux-nat.c`
- Purpose: GNU/Linux x86 nat backend covering fork/watchpoint state, target-description discovery, branch tracing, CET shadow-stack register access, and i386 TLS descriptor registers.
- Important symbols: `low_new_fork` copies debug-register mirrors across fork to match GDB core expectations despite kernel-version differences; `read_description` computes/caches xstate-enabled target descriptions; `enable_btrace`/`read_btrace`/friends wrap Linux branch-trace helpers; `x86_linux_fetch_ssp`/`store_ssp` use `PTRACE_[GS]ETREGSET` with `NT_X86_SHSTK`; `i386_fetch_tls_regs`/`store_tls_regs` move three TLS GDT entries through ptrace helpers.
- Dependencies/integration: built on `linux_nat_target`, `nat/x86-linux-dregs.h`, `nat/x86-linux-tdesc.h`, `nat/linux-btrace.h`, `gdb_proc_service`, and x86 shadow-stack helpers from `x86-tdep.c`.
- Risks: shadow-stack writes intentionally ignore `ENODEV`, so unavailable SSP can silently remain absent; TLS helpers assume exactly three TLS descriptors; description caching relies on stable xstate feature detection across calls.
- Study notes: this file is a good map of Linux-specific extensions that sit beside, not inside, the generic x86 debug-register layer.

## `sources/binutils-gdb/gdb/x86-linux-nat.h`
- Purpose: class/interface definition for the Linux x86 nat target plus exported Linux-specific helpers.
- Important symbols: `x86_linux_nat_target` mixes `x86_nat_target<linux_nat_target>` with description reading, btrace operations, low-level watchpoint hooks, fork/thread lifecycle hooks, and xsave layout exposure; declarations for `x86_linux_get_thread_area`, SSP helpers, and i386 TLS-reg helpers.
- Dependencies/integration: used by Linux nat target implementations and proc-service users such as `libthread_db` integration.
- Risks: several behaviors are intentionally split into “low_” and non-low variants because `linux-nat.c` caches stop reasons early; callers need to respect that layering.
- Study notes: this header documents the exact seams where generic x86 logic plugs into Linux nat infrastructure.

## `sources/binutils-gdb/gdb/x86-nat.c`
- Purpose: generic native x86 hardware breakpoint/watchpoint manager shared by multiple OS backends.
- Important symbols: global `x86_dr_low` holds OS-specific low-level callbacks; `x86_debug_process_state` stores per-process `x86_debug_reg_state`; `x86_insert_watchpoint`, `x86_remove_watchpoint`, `x86_insert_hw_breakpoint`, `x86_stopped_*` forward to `nat/x86-dregs` logic using the current process mirror; `x86_set_debug_register_length` finalizes backend registration and exposes `maint set/show show-debug-regs`.
- Dependencies/integration: every nat x86 backend must populate `x86_dr_low`; per-process state is keyed by PID rather than inferior because fork children/checkpoints can outlive inferior binding.
- Risks: `x86_cleanup_dregs` only forgets the current inferior PID, so lifecycle correctness depends on backends also calling `x86_forget_process` for detached children; support limits are intentionally optimistic (`x86_can_use_hw_breakpoint` always returns 1).
- Study notes: this is the policy/core layer; OS files only provide the raw DR read/write/control operations.

## `sources/binutils-gdb/gdb/x86-nat.h`
- Purpose: public interface and target mixin for generic x86 hardware break/watchpoint support.
- Important symbols: exported lifecycle helpers (`x86_set_debug_register_length`, `x86_cleanup_dregs`, `x86_forget_process`, `x86_lookup_debug_reg_state`) and template `x86_nat_target<BaseTarget>` that overrides target methods for watchpoints, hw breakpoints, stop reporting, and data-address reporting.
- Dependencies/integration: depends on `nat/x86-dregs.h` structures and the target method surface from `target.h`.
- Risks: the mixin assumes a backend has already initialized `x86_dr_low`; otherwise target methods have no low-level implementation behind them.
- Study notes: useful as the minimal contract an x86 nat backend must satisfy.

## `sources/binutils-gdb/gdb/x86-tdep.c`
- Purpose: small cross-x86 target-dependent helpers shared across nat/tdesc code.
- Important symbols: `x86_supply_ssp` and `x86_collect_ssp` move CET shadow-stack pointer values through the architecture’s `ssp_regnum`; `x86_in_indirect_branch_thunk` identifies `__x86_return_thunk` and `__x86_indirect_thunk[_reg]` by minimal symbol name.
- Dependencies/integration: depends on `i386_gdbarch_tdep` and symbol lookup via `lookup_minimal_symbol_by_pc`.
- Risks: thunk detection is purely name-based, so stripped/minsym-poor binaries or alternative thunk naming defeat it.
- Study notes: tiny file, but important for CET/shadow-stack support and indirect-thunk awareness.

## `sources/binutils-gdb/gdb/x86-tdep.h`
- Purpose: declarations for shared x86 target-dependent helpers.
- Important symbols: SSP supply/collect helpers and `x86_in_indirect_branch_thunk`.
- Dependencies/integration: included by Linux nat code and any architecture code that needs thunk detection or SSP register plumbing.
- Risks: none beyond the implementation caveats in `x86-tdep.c`.
- Study notes: contract-only header.

## `sources/binutils-gdb/gdb/x86-windows-nat.c`
- Purpose: Windows x86/x86-64 nat backend combining generic x86 debug-register logic with Win32 thread `CONTEXT` management.
- Important symbols: `x86_windows_per_inferior` extends `windows_per_inferior` with segment-register classification and context fill/invalidate hooks; `x86_windows_nat_target` selects WOW64 vs native mappings, updates thread contexts on continue/single-step, fetches/stores individual registers, adjusts PC after software breakpoints, and classifies software-breakpoint exceptions; `display_selectors`/`display_selector` implement `info w32 selector`.
- Dependencies/integration: uses `windows_nat` abstractions, register mapping tables from i386/amd64 tdep, generic x86 debug-register state, and `info_w32_cmdlist` from `windows-tdep`.
- Risks: debug-register updates are deferred and suppressed if `Dr6` suggests a pending watchpoint event, which avoids losing hits but makes behavior timing-sensitive; register fetch/store has several special cases for 16-bit segment-like fields and x87 FOP encoding.
- Study notes: unlike BSD/Linux backends, `windows_set_dr`/`windows_set_dr7` do not write hardware directly; they only mark all threads dirty so `thread_context_continue` can push mirrored values safely.

## `sources/binutils-gdb/gdb/xcoffread.c`
- Purpose: XCOFF/AIX symbol-file reader focused on TOC discovery, minimal-symbol recovery, DWARF section naming, and import-file counting.
- Important symbols: `xcoff_symfile_info` stores per-objfile `toc_offset`; `xcoff_find_toc_offset` scans raw COFF symbols/auxents for `XMC_TC0`; `read_xcoff_minimal_symbols` rebuilds minimal symbols from XCOFF/STABS-era symbol tables; `xcoff_symfile_read` initializes TOC, minimal symbols, and DWARF2 using XCOFF section names; `xcoff_get_n_import_files` parses `.loader` or core `.ldinfo`.
- Dependencies/integration: depends on BFD COFF/XCOFF internals, `registry<objfile>`, DWARF2 section initialization, and minimal-symbol reader infrastructure.
- Risks: raw symbol scanning is format-fragile and emits warnings/complaints on unexpected storage classes or malformed sections; TOC detection assumes the relevant symbol exists and is unique enough to warn on duplicates.
- Study notes: the file is intentionally narrow: it does not build full symbols itself, but prepares enough metadata for AIX/XCOFF integration and old-library usability.

## `sources/binutils-gdb/gdb/xcoffread.h`
- Purpose: public declarations for XCOFF reader helper queries.
- Important symbols: `xcoff_get_toc_offset` and `xcoff_get_n_import_files`.
- Dependencies/integration: consumed by AIX/XCOFF-aware code needing TOC anchor or loader import counts.
- Risks: semantics depend on prior `xcoff_symfile_read`/objfile initialization.
- Study notes: contract-only header.

## `sources/binutils-gdb/gdb/xml-builtin.h`
- Purpose: declaration for generated compiled-in XML documents.
- Important symbols: `extern const char *const xml_builtin[][2];` maps built-in filename to document text.
- Dependencies/integration: used by XML support to resolve built-in DTDs and XML payloads without filesystem access.
- Risks: correctness depends on generated `xml-builtin.c`.
- Study notes: tiny bridge between generated data and parser code.

## `sources/binutils-gdb/gdb/xml-support.c`
- Purpose: shared XML parsing/runtime support for GDB, built around Expat plus built-in DTD/XML assets and XInclude expansion.
- Important symbols: `gdb_xml_parser` wraps Expat with element/attribute/body handling, error capture, and optional DTD use; `gdb_xml_parse_quick` is the main convenience entry point; `gdb_xml_parse_attr_ulongest` and `gdb_xml_parse_attr_enum` are reusable attribute parsers; `xml_process_xincludes` expands `<xi:include>` recursively with `MAX_XINCLUDE_DEPTH`; `fetch_xml_builtin` and `xml_builtin_xfer_partial` serve compiled-in XML; `xml_fetch_content_from_file` slurps external XML files.
- Dependencies/integration: depends on Expat when `HAVE_LIBEXPAT` is enabled; otherwise only built-in fetch helpers and file-loading remain. Used by syscall XML, target-description XML, and any built-in DTD consumers.
- Risks: parser behavior is schema-lite and table-driven, so callers must define correct `gdb_xml_element`/`gdb_xml_attribute` trees; XInclude expansion deliberately rewrites document structure and suppresses nested doctypes/XML declarations; deep include loops are capped but still warning-driven.
- Study notes: this is the XML substrate for the whole GDB tree. The most important abstractions are the callback tables and the two-phase “expand includes, then parse” flow.

## `sources/binutils-gdb/gdb/xml-support.h`
- Purpose: public API for GDB’s XML support layer.
- Important symbols: built-in XML fetch/xfer helpers, `xml_fetch_another`, `xml_process_xincludes`, parser callback types (`gdb_xml_attribute_handler`, element handlers), schema description structs (`gdb_xml_attribute`, `gdb_xml_element`), `gdb_xml_parse_quick`, numeric/enum helpers, and `xml_fetch_content_from_file`.
- Dependencies/integration: shared by XML consumers such as syscall and target-description parsing code.
- Risks: handlers return `void *` ownership consumed via `xfree`, so custom parsers must follow allocation conventions.
- Study notes: read this header first if studying how new XML-driven subsystems are added.

## `sources/binutils-gdb/gdb/xml-syscall.c`
- Purpose: loads syscall metadata from XML into per-architecture runtime structures and provides lookup/list APIs.
- Important symbols: stub implementations under `!HAVE_LIBEXPAT`; real mode defines `syscall_desc`, `syscall_group_desc`, and `syscalls_info`; `syscall_start_syscall` builds syscall/group objects from `<syscall>` XML; `init_syscalls_info` caches parsed results in `gdbarch`, invalidating them if `gdb_datadir` changes; exported APIs map syscall number/name/group to lists or names.
- Dependencies/integration: depends on `xml-support`, `gdbarch` storage (`gdbarch_syscalls_info`, `gdbarch_xml_syscall_file`), and filesystem lookup under `gdb_datadir`.
- Risks: failures still install an empty `syscalls_info`, so later lookups silently operate on empty data after warnings; returned name arrays are heap-allocated and must be freed by callers; group membership parsing mutates a tokenized `groups` string in-place.
- Study notes: useful example of a lightweight XML-backed cache tied to `gdbarch` rather than a global singleton.

## `sources/binutils-gdb/gdb/xml-syscall.h`
- Purpose: public syscall-XML lookup API.
- Important symbols: `set_xml_syscall_file_name`, `get_syscall_by_number`, `get_syscalls_by_name`, `get_syscall_names`, `get_syscalls_by_group`, `get_syscall_group_names`.
- Dependencies/integration: intended for architecture code that wants symbolic syscall display/validation.
- Risks: callers must set the XML file name first or lookups degrade to warnings/empty data.
- Study notes: pure API surface.

## `sources/binutils-gdb/gdb/xml-tdesc.c`
- Purpose: parses XML target descriptions into `target_desc` objects, including XInclude expansion, architecture/OSABI parsing, feature/register/type construction, and description caching.
- Important symbols: `xml_cache` interns parsed descriptions by fully expanded XML text; `tdesc_parsing_data` tracks current feature/type and next implicit regnum; handlers populate architecture, osabi, compatible arches, registers, structs/unions/flags/enums/vectors, and bitfields; `file_read_description_xml`, `target_read_description_xml`, `target_fetch_description_xml`, and `string_read_description_xml` are the main entry points.
- Dependencies/integration: depends on `xml-support`, target-description builders, BFD arch lookup, OSABI conversion, and target object `TARGET_OBJECT_AVAILABLE_FEATURES`.
- Risks: strict size caps (`MAX_FIELD_SIZE`, `MAX_VECTOR_SIZE`) and explicit bitfield validation reject malformed or overly large descriptions; caching by expanded-text identity means semantically equivalent but text-different descriptions are distinct.
- Study notes: this is the reference implementation for how GDB turns XML schemas into runtime architectural metadata.

## `sources/binutils-gdb/gdb/xml-tdesc.h`
- Purpose: declarations for reading or fetching XML target descriptions.
- Important symbols: `file_read_description_xml`, `target_read_description_xml`, `target_fetch_description_xml`, `string_read_description_xml`.
- Dependencies/integration: used by target backends and diagnostic/dump paths.
- Risks: `string_read_description_xml` explicitly does not support includes.
- Study notes: small API header for the target-description subsystem.

## `sources/binutils-gdb/gdb/xstormy16-tdep.c`
- Purpose: full target-dependent implementation for the Sanyo Xstormy16 architecture, including ABI, register model, function calls/returns, prologue analysis, frame unwinding, trampolines, and pointer semantics.
- Important symbols: register numbering `E_*`; ABI helpers `xstormy16_return_value`, `xstormy16_push_dummy_call`, and scalar/struct-return rules; `xstormy16_analyze_prologue` decodes a small instruction subset to infer frame layout; frame cache/unwinder code computes saved registers and CFA for an upward-growing stack; `xstormy16_pointer_to_address`/`address_to_pointer` implement 16-bit function-pointer indirection via `.plt`; `xstormy16_breakpoint` defines the software breakpoint encoding.
- Dependencies/integration: ties into generic GDB arch hooks (`gdbarch_*` setters), DWARF2 unwinding, symbol lookup, memory reads, and objfile section inspection.
- Risks: prologue/epilogue recognition is heuristic and opcode-specific, so compiler variation can break unwinding or `skip_prologue`; function-pointer translation assumes the `.plt` jump-table format shown here; stack-growth direction is unusual and central to correctness.
- Study notes: rich example of a complete architecture port. The most distinctive pieces are upward-growing stack handling and split code-vs-function-pointer address spaces.

## `sources/binutils-gdb/gdb/xtensa-config.c`
- Purpose: static Xtensa architecture configuration data, likely generated, defining register masks and the register map consumed by Xtensa support code.
- Important symbols: `XTENSA_CONFIG_VERSION 0x60`; `xtensa_mask0`..`xtensa_mask15` describe masked subregister views; `xtensa_rmap[]` is the master register table built with `XTREG(...)` entries for PC, AR registers, special registers, masked pseudo-registers, and terminator `XTREG_END`.
- Dependencies/integration: consumed by Xtensa target-dependent code via `xtensa-config.h` and `xtensa-tdep.h`; the `XTREG` macro encodes offsets, bit sizes, target numbers, flags, coprocessor/group/type metadata, and optional masks.
- Risks: table-driven config is brittle to manual editing; any mismatch between these generated numbers and the actual Xtensa core configuration will corrupt register numbering/layout across the debugger.
- Study notes: treat this as data, not logic. The key study task is understanding the schema of each `XTREG` field and how masked registers overlay base registers like `ps`, `litbase`, or TLB-related registers.
