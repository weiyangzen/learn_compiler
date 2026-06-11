## `sources/binutils-gdb/gdb/i386-tdep.h`
- Purpose: central i386/x86-64 target-definition header for GDB, defining register numbering, ABI knobs, XSAVE/XSTATE metadata, and the exported hooks that `i386-tdep.c` and OS/ABI-specific files plug into.
- Important symbols/configuration: `enum struct_return`; `struct i386_gdbarch_tdep`; `enum i386_regnum`; `enum record_i386_regnum`; `I386_NUM_GREGS`, `I386_NUM_XREGS`, `I386_MAX_REGISTER_SIZE`; selector and max-instruction-length macros.
- `i386_gdbarch_tdep` is the key per-architecture state holder: greg/fpreg set sizing and offsets, optional register families (`st0`, `mm0`, `ymm0`, `k0`, `zmm0`, `pkru`, `ssp`, `fsbase`), XSAVE support (`xcr0`, `xsave_xcr0_offset`, `xsave_layout`), register-name tables, sigtramp metadata, pseudo-register types, core-note/TLS flags, process-record callbacks, and regset pointers.
- Dependencies visible here: `gdbarch.h`, `infrun.h`, `expression.h`, `gdbsupport/x86-xstate.h`, plus forward references to `frame_info_ptr`, `regcache`, `regset`, `target_desc`, `type`, `agent_expr`.
- Integration role: this header is the contract used by Windows/BSD/SVR4/ELF initializers, regset suppliers, displaced stepping, process record/replay, pseudo-register access, SystemTap parsing, and target-description selection.
- Risks: register numbering is ABI-sensitive and intentionally preserves deprecated MPX slots for compatibility with older gdbservers; many fields rely on sentinel `-1`/`0` values, so incomplete initialization can silently disable register families; deprecated `sc_pc_offset`/`sc_sp_offset` remain present and can diverge from `sc_reg_offset`.
- Study notes: read this as the index for all x86 target work in GDB. The main conceptual split is raw architectural storage versus pseudo-register exposure, with XSAVE/XSTATE support layered on top of base x87/SSE numbering.

## `sources/binutils-gdb/gdb/i386-windows-nat.c`
- Purpose: native Windows-side i386 register layout glue, mapping GDB’s i386 register order onto offsets inside the Windows thread `CONTEXT` structure.
- Important symbols/configuration: `i386_mappings[]`, `i386_windows_segment_register_p`, `INIT_GDB_FILE (i386_windows_nat)`.
- `i386_mappings[]` is a flat offset table covering GPRs, segment registers, x87 `FloatSave` fields, XMM0-7, and `MXCSR`. On `__x86_64__` builds it aliases `CONTEXT` to `WOW64_CONTEXT`, so the same table targets 32-bit inferiors under WOW64.
- Dependencies: `windows-nat.h`, `x86-nat.h`, `i386-tdep.h`, and `<windows.h>`.
- Integration role: feeds Windows native register fetch/store code elsewhere via `i386_mappings`; `i386_windows_segment_register_p` exposes x86 segment-register classification; init code sets hardware debug-register width to 4 bytes on non-`__x86_64__`.
- Risks: all offsets are compile-time structure-layout assumptions against Windows headers; the WOW64 alias means host/target bitness handling is delicate; only XMM0-7 are mapped here, so wider vector-state handling must come from other paths.
- Study notes: this file is intentionally small; the main thing to inspect is how `context_offset(...)` keeps the mapping table aligned with the platform SDK’s `CONTEXT` layout.

## `sources/binutils-gdb/gdb/i386-windows-tdep.c`
- Purpose: i386 Windows/Cygwin OSABI setup, core-regset description, trampoline skipping, Windows calling-convention handling, and Cygwin sigwrapper unwinder registration.
- Important symbols/configuration: `i386_windows_gregset_reg_offset[]`, `I386_WINDOWS_SIZEOF_GREGSET`, `i386_windows_push_dummy_call`, `i386_windows_init_abi_common`, `i386_windows_init_abi`, `i386_cygwin_init_abi`, OSABI sniffers, `INIT_GDB_FILE`.
- `i386_windows_push_dummy_call` detects a non-static member-function “thiscall” by inspecting the function type and its artificial first parameter, then delegates to `i386_thiscall_push_dummy_call`.
- Core-file support is driven by a hardcoded Windows exception-context layout: `gregset_reg_offset`, `gregset_num_regs`, `sizeof_gregset`, and `sizeof_fpregset = 0`.
- Cygwin-specific unwinding is based on instruction-byte pattern matching (`i386_sigbe_bytes`) wrapped in `cygwin_sigwrapper_frame_unwind`.
- Dependencies: `osabi.h`, `i386-tdep.h`, `windows-tdep.h`, `regset.h`, `xml-support.h`, `inferior.h`, `frame-unwind.h`, `gdbsupport/gdb_obstack.h`, `gdbcore.h`.
- Integration role: registers OSABI sniffers for PE/COFF and ELF core cases, binds Windows and Cygwin ABI initializers, installs core shared-library readers and PID formatting, and hooks skip-trampoline / skip-main-prologue behavior into `gdbarch`.
- Risks: gregset offsets and `.reg` size are hardcoded ABI data; `thiscall` detection is heuristic and depends on type metadata quality; sigwrapper detection is signature-based and can break if runtime stubs change.
- Study notes: this file is mostly orchestration. The core architectural policy is “reuse generic i386 behavior, then layer Windows/Cygwin ABI specifics through `gdbarch` setters.”

## `sources/binutils-gdb/gdb/i387-tdep.c`
- Purpose: x87/i387 register presentation and conversion logic, plus low-level marshalling between GDB regcache and FSAVE/FXSAVE/XSAVE memory layouts.
- Important symbols/configuration: printing helpers (`print_i387_value`, `print_i387_ext`, `print_i387_status_word`, `print_i387_control_word`), register conversion hooks (`i387_convert_register_p`, `i387_register_to_value`, `i387_value_to_register`), save-area handlers (`i387_supply_*`, `i387_collect_*`), XSAVE layout helpers (`i387_guess_xsave_layout`, `i387_fallback_xsave_layout`, `i387_xsave_get_clear_bv`), `i387_return_value`.
- The file encodes multiple binary layouts with explicit offset tables/macros: `fsave_offset`, `fxsave_offset`, AVX/AVX512/PKRU XSAVE offsets, and the `XSAVE_XSTATE_BV_ADDR` convention at byte 512.
- XSAVE handling is the most integration-heavy part: it uses `i386_gdbarch_tdep::xcr0` and `xsave_layout`, interprets delayed/lazy state via `xstate_bv`, synthesizes architectural zero/default values for uninitialized features, and updates `xstate_bv` only when collected register bytes differ from the backing XSAVE image.
- Dependencies: frame/register/value APIs, `target-float` conversion, `extract-store-integer`, `gdbsupport/x86-xstate.h`, and the numbering/macros from `i386-tdep.h` and `i387-tdep.h`.
- Integration role: this is the binary-format bridge between kernel/core-file register blobs and GDB’s abstract register model, including x87 status/control presentation, pseudo-format conversions for float values, and gcore-safe XSAVE rewriting.
- Risks: the code is offset- and size-sensitive, with CPU-vendor/layout heuristics for XSAVE (`2696`, `2440`, `2688`, `832`, `1088`) that must track real hardware/kernel formats; x87 tag-word reconstruction is lossy/synthetic in FXSAVE/XSAVE paths; mistakes in feature-bit handling can expose stale lazy state or clobber reserved bits.
- Study notes: the file divides naturally into three topics: human-readable x87 display, scalar float conversion through 80-bit extended precision, and save-area encoding/decoding. The `clear_bv` logic is crucial for understanding why GDB sometimes supplies zeros instead of raw XSAVE bytes.

## `sources/binutils-gdb/gdb/i387-tdep.h`
- Purpose: public interface and register-numbering macros for the i387/x87, SSE, AVX, AVX512, and PKRU support implemented in `i387-tdep.c`.
- Important symbols/configuration: register-derivation macros such as `I387_ST0_REGNUM`, `I387_FCTRL_REGNUM`, `I387_XMM0_REGNUM`, `I387_MXCSR_REGNUM`, `I387_YMM16H_REGNUM`, `I387_ZMMENDH_REGNUM`, `I387_PKEYSEND_REGNUM`; size constants `I387_SIZEOF_FSAVE` and `I387_SIZEOF_FXSAVE`.
- Exported APIs cover float-state printing, typed register conversion, FSAVE/FXSAVE/XSAVE supply/collect paths, XSAVE layout discovery/fallback, lazy-state bit extraction, and return-value stack preparation.
- Dependencies: forward declarations for `gdbarch`, `frame_info_ptr`, `regcache`, `type`, `ui_file`, and `x86_xsave_layout`; it relies on `i386_gdbarch_tdep` fields being populated consistently.
- Integration role: gives the rest of GDB a stable macro layer over architecture-dependent register placement, so higher-level code can reason in terms of semantic register classes instead of hardcoded numbers.
- Risks: most behavior is macro-derived from `tdep`, so incorrect `tdep` initialization propagates widely; several macros assume optional register families exist and are contiguous.
- Study notes: use this header together with `i386-tdep.h` to decode the register ranges seen in the XSAVE/FXSAVE logic. It is primarily an indexing/ABI contract, not business logic.

## `sources/binutils-gdb/gdb/ia64-libunwind-tdep.c`
- Purpose: IA-64 frame unwinding backend that dynamically loads `libunwind`, adapts GDB register/frame APIs to libunwind cursors, and exposes unwind helpers used by IA-64 target code.
- Important symbols/configuration: `libunwind_frame_cache`, `libunwind_descr_handle`, the dynamically resolved `unw_*` function pointers, `LIBUNWIND_SO` / `LIBUNWIND_SO_7`, and the exported frame hooks (`libunwind_frame_sniffer`, `libunwind_frame_this_id`, `libunwind_frame_prev_register`, `libunwind_sigtramp_frame_sniffer`, `libunwind_get_reg_special`).
- `libunwind_descr` is per-`gdbarch` state stored in a registry key; callers populate it through `libunwind_frame_set_descr` with register-number translators and accessor tables.
- Unwinding works by creating a libunwind address space around GDB-provided accessors, initializing a remote cursor with the current frame, stepping once, then using save-location or direct register queries to materialize previous-frame registers.
- Dependencies: frame/unwind/regcache/value infrastructure, `dlfcn.h`, `libunwind-ia64.h`, and `gdbsupport/preprocessor.h` for `STRINGIFY`/`UNW_OBJ` symbol-name construction.
- Integration role: decouples GDB from a link-time dependency on libunwind and lets IA-64 use runtime unwind metadata for ordinary frames, sigtramp detection, dynamic unwind-table search, and access to special top-frame registers like RSE state.
- Risks: dynamic loading fails hard per-symbol, with partial-load cleanup intentionally minimal; this implementation is explicitly IA-64-specific and assumes compile-time `UNW_TARGET`/typedefs; address-space objects must be destroyed correctly to avoid leaks.
- Study notes: two design patterns dominate here: runtime binding of libunwind symbols, and translation between GDB frame semantics and libunwind cursor semantics. The `UNW_SLT_NONE` path is important because it turns computed unwind values into GDB constants/byte blobs.

## `sources/binutils-gdb/gdb/ia64-libunwind-tdep.h`
- Purpose: header declaring the IA-64 libunwind integration API and the per-architecture descriptor that maps GDB register logic onto libunwind.
- Important symbols/configuration: `struct libunwind_descr` with `gdb2uw`, `uw2gdb`, `is_fpreg`, `accessors`, and `special_accessors`; declarations for frame sniffers, previous-register lookup, unwind-table search, dynamic list lookup, special-register fetch, and initialization status.
- Dependencies: `libunwind-ia64.h` instead of generic `libunwind.h`, plus `gdbarch.h` and forward declarations for frame/regcache/value types.
- Integration role: acts as the narrow interface between generic IA-64 target code and the dynamically loaded libunwind backend in `ia64-libunwind-tdep.c`.
- Risks: the header itself documents that the implementation is not abstracted for multi-architecture use; `void *` accessor fields trade type safety for decoupling.
- Study notes: the core abstraction is small: register translation callbacks plus accessor tables. Most behavior lives in the `.c` file.

## `sources/binutils-gdb/gdb/ia64-linux-nat.c`
- Purpose: native GNU/Linux IA-64 target implementation for register access, hardware watchpoints, unwind-table transfer, and low-level stop handling.
- Important symbols/configuration: `ia64_linux_nat_target`, `u_offsets[]`, `ia64_register_addr`, `ia64_cannot_fetch_register`, `ia64_cannot_store_register`, `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`, watchpoint helpers, `ia64_linux_fetch_register`, `ia64_linux_store_register`, `xfer_partial`, `low_status_is_event`.
- `u_offsets[]` is the core ABI table mapping GDB register numbers to Linux `ptrace` offsets; many registers are marked `-1`, especially stacked general registers (`gr32`-`gr127`), predicate bits, and unavailable architectural state.
- Register fetch/store is word-at-a-time via `ptrace(PT_READ_U/PT_WRITE_U)`, with special synthesized handling for immutable registers like `gr0`, `fr0`, and `fr1`.
- Watchpoint support is IA-64-specific: it manages 4 debug-register pairs in `debug_registers`, programs them with `PT_DBR`, sets `PSR.DB` to enable hardware watchpoints, and sets `PSR.DD` after a hit so one instruction can step past the watchpoint.
- Dependencies: Linux nat/ptrace infrastructure, `ia64-tdep.h`, `gregset.h`, kernel headers (`asm/ptrace_offsets.h`, `sys/procfs.h`, `sys/user.h`), signal/wait/syscall APIs.
- Integration role: provides the concrete native target registered as `linux_target`, exposes unwind tables through `TARGET_OBJECT_UNWIND_TABLE` via `__NR_getunwind`, and bridges ptrace/kernel register formats into GDB regcache state.
- Risks: heavy dependence on Linux IA-64 kernel ABI offsets; some architectural state is intentionally unreadable/unwritable, especially `bspstore`; watchpoint slot allocation is simplistic and global; `xfer_partial` allocates the full unwind table on the stack with `alloca`.
- Study notes: the interesting parts are the distinction between architectural registers GDB can synthesize versus ptrace can expose, and the watchpoint PSR bit handling, which is specific to IA-64’s debug model.

## `sources/binutils-gdb/gdb/ia64-linux-tdep.c`
- Purpose: IA-64 GNU/Linux ABI glue for sigtramp detection, signal-context register addressing, PC writes, core-regset description, shared-library/TLS setup, and SystemTap operand parsing hints.
- Important symbols/configuration: `GATE_AREA_START`, `GATE_AREA_END`, `IA64_LINUX_SIGCONTEXT_OFFSET`, `ia64_linux_pc_in_sigtramp`, `ia64_linux_sigcontext_register_address`, `ia64_linux_write_pc`, `ia64_linux_stap_is_single_operand`, `ia64_linux_gregmap`, `ia64_linux_fpregmap`, `ia64_linux_iterate_over_regset_sections`, `ia64_linux_init_abi`.
- Signal handling is based on the IA-64 “gate page”: sigtramp PCs are recognized by address range, and signal-context register locations are computed from a sigcontext pointer found at `sp + 16`.
- `ia64_linux_write_pc` deliberately clears `r10` after setting PC so interrupted system calls are not restarted when GDB is setting up inferior calls.
- Core-file support uses `regcache_map_entry` tables for `.reg` and `.reg2`, with special post-processing to force `fr0 = 0` and `fr1 = 1.0` regardless of recorded contents.
- Dependencies: `ia64-tdep.h`, arch utils, Linux ABI helpers, SVR4 solib support, `regset.h`, integer extract/store helpers.
- Integration role: plugs Linux-specific behavior into `gdbarch` by installing sigcontext decoding, sigtramp recognition, write-PC semantics, shared-library trampoline skipping, TLS module lookup, regset iteration, and SystemTap register syntax helpers.
- Risks: sigcontext offsets and gate-page bounds are ABI constants; only a subset of registers is recoverable from sigcontext; `IA64_LINUX_SIGCONTEXT_OFFSET` is defined but not used in visible code, which is worth checking against adjacent implementation.
- Study notes: this file is mostly OSABI configuration. The standout behavior is the syscall-restart avoidance in `ia64_linux_write_pc`, which explains a Linux-specific correctness hack during inferior calls.
