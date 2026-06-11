## `sources/systemtap/translate.cxx` Chunk Notes

**Purpose:** This chunk covers late translation-pass work for SystemTap: preparing unwind/symbol metadata, emitting generated C runtime scaffolding, calculating recursion/nesting limits, defining runtime macros, emitting probes/functions/globals, and finalizing module metadata.

**Important symbols and functions:**
- `prepare_symbol_data(systemtap_session&)`: pre-translation hook that augments `s.unwindsym_modules` using `ldd` and VDSO discovery when needed.
- `emit_symbol_data(systemtap_session&)`: writes symbol/unwind C data to `s.symbols_source`; processes kernel modules through `setup_dwfl_kernel`, user modules through `setup_dwfl_user`, and falls back to `/proc/kallsyms` for missing kernel data.
- `emit_symbol_data_done(...)`: emits `_stp_modules`, `_stp_num_modules`, `_stp_kretprobe_trampoline`, and warnings for unresolved unwind modules.
- `self_unwind_declarations(...)`: emits a dummy `_stp_module_self` symbol/unwind structure.
- `recursion_info`: AST visitor that estimates max function-call nesting and detects direct or mutual recursion.
- `translate_runtime(systemtap_session&)`: emits translated runtime diagnostic message macros.
- `prepare_translate_pass(...)`: calls symbol preparation and converts semantic errors into pass failure.
- `translate_pass(...)`: main code-generation pass for the translated SystemTap C source.

**Generated configuration and runtime macros:**
- Compatibility handling parses `s.compatible` into `STAP_COMPAT_VERSION`.
- Emits privilege constants and `stp_required_privilege` into `STAP_PRIVILEGE_SECTION`.
- Defines `MAXNESTING` from recursion analysis, with extra allowance when recursion is detected.
- Emits feature macros such as `STP_BULKMODE`, `STP_TIMING`, `STP_STDOUT_NOT_ATTY`, `STP_NEED_UNWIND_DATA`, `STP_NEED_LINE_DATA`, and `STP_PROBE_COUNT`.
- Selects DWARF unwinder support for listed architectures when unwind data is needed.
- Emits regexp sizing macros from `s.dfa_maxmap` and `s.dfa_maxtag`.

**Dependencies visible in this chunk:**
- ELF/DWARF module walking via `Dwfl`, `dwfl_getmodules`, `dwfl_end`, `setup_dwfl_kernel`, and `setup_dwfl_user`.
- Filesystem traversal via `ftw` for VDSO discovery.
- Translation infrastructure: `translator_output`, `c_unparser`, `systemtap_session`, `semantic_error`.
- AST entities: `functiondecl`, `functioncall`, `derived_probe`, `embeddedcode`, `stapdfa`.
- Runtime headers/sources emitted into generated C: `runtime_defines.h`, `linux/perf_read.h`, `stap_common.h`, `runtime.h`, `stack.c`, `sym2.c`, `common_session_state.h`, `probe_lock.h`, `time.c`.

**Integration role:** This code bridges semantic analysis and final C/module generation. It consumes session state accumulated by earlier passes, emits common headers and runtime wiring, serializes probes/functions/globals into C, and generates auxiliary unwind/symbol sources consumed by the SystemTap runtime.

**Risks and edge cases:**
- `CALCIT` divides by `s.probes.size()`; this assumes at least one probe when emitting `struct stap_probe`.
- Compatibility parsing rejects invalid or out-of-range major/minor versions, but only logs ignored extra version parts when verbose.
- Missing unwind/symbol data is tolerated and converted to warnings unless warnings are suppressed.
- `emit_symbol_data` tolerates missing user DWFL setup but still calls `dwfl_end(dwfl)`; correctness depends on `dwfl_end(NULL)` being safe or `setup_dwfl_user` never returning unsafe null semantics.
- Recursion analysis traverses function bodies from `s.functions`, assuming unreachable functions have already been elided.
- Generated C layout changes based on runtime mode, terminal state, timing/monitor flags, unwind needs, and embeds; embedded code emitted before common header can affect context layout.

**Study notes:**
- `translate_pass` is the central sequence to follow: create output, emit macros/includes, analyze functions, emit headers, embeds, globals, probes, functions, module lifecycle hooks, symbol data, suffix embeds, and module metadata.
- Symbol handling is split into preparation, DWFL dumping, fallback kallsyms dumping, then final `_stp_modules` array emission.
- Probe metadata is optimized by choosing fixed `char[]` fields versus `char *` fields based on string-size waste compared to relocation cost.
- Kernel-mode and user-mode generation diverge repeatedly; check `s.runtime_usermode_p()` before assuming emitted declarations or initialization behavior.
