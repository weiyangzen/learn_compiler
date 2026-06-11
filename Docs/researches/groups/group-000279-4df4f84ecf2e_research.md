## `sources/binutils-gdb/gdb/amd64-tdep.h`
- Defines the AMD64 target contract used across GDB: the canonical `amd64_regnum` numbering, `AMD64_NUM_GREGS`, and `AMD64_NUM_REGS`.
- The register enum is ABI-sensitive and intentionally preserves deprecated MPX slots so later register numbers stay stable for older gdbservers; that stability concern is a key integration constraint.
- Declares ABI/bootstrap hooks such as `amd64_init_abi`, `amd64_x32_init_abi`, `amd64_target_description`, displaced-stepping helpers, and FXSAVE/XSAVE supply/collect entry points used by native/core/remote code.
- Exposes cross-file dependencies on `i386-tdep.h`, `infrun.h`, `regcache`, and OS-specific offset tables from `amd64-linux-tdep.c`, `amd64-netbsd-tdep.c`, and `amd64-obsd-tdep.c`.
- Study note: this header is the numbering/source-of-truth layer; any change here propagates into register maps, target descriptions, core note layouts, and remote protocol compatibility.

## `sources/binutils-gdb/gdb/amd64-windows-nat.c`
- Provides the native Windows AMD64 register-to-`CONTEXT` mapping layer via `amd64_mappings[]`, using `offsetof(CONTEXT, ...)` for general, segment, x87, XMM, and MXCSR fields.
- `amd64_windows_segment_register_p` is the Windows-specific segment-register predicate used by generic x86 native code.
- `INIT_GDB_FILE (amd64_windows_nat)` sets x86 debug register width to 8 bytes, matching AMD64 hardware breakpoint register size.
- Dependencies are tight on `windows-nat.h`, `x86-nat.h`, `amd64-tdep.h`, and the host `<windows.h>` `CONTEXT` ABI.
- Risk/study note: this file computes offsets from the host SDK, while `amd64-windows-tdep.c` hardcodes a parallel offset table for core/unwind use; keeping those representations aligned is a maintenance risk.

## `sources/binutils-gdb/gdb/amd64-windows-tdep.c`
- Implements most Windows/Cygwin AMD64 ABI behavior: inferior dummy calls, return-value rules, SEH-based unwinding, prologue/trampoline skipping, and OSABI registration.
- Calling-convention code centers on `amd64_windows_dummy_call_integer_regs`, `amd64_windows_passed_by_*`, `amd64_windows_push_arguments`, and `amd64_windows_push_dummy_call`; it models Win64 register args, shadow space, hidden struct-return pointer, and the varargs rule that FP args must also be mirrored in integer registers.
- Unwinding is SEH-driven: `amd64_windows_find_unwind_info` locates `.pdata` entries, `amd64_windows_frame_decode_insns` interprets PE unwind opcodes into saved-register addresses, and `amd64_windows_frame_unwind` exposes them through `frame_unwind` callbacks.
- Core/native integration uses hardcoded `amd64_windows_gregset_reg_offset`, `AMD64_WINDOWS_SIZEOF_GREGSET`, `windows_core_xfer_shared_libraries`, and OSABI sniffers for PE/COFF Windows plus ELF Cygwin cores.
- Risks are visible in the hand-decoded epilogue logic: it is highly opcode-specific, explicitly does not handle all forms (`jmp qword ptr imm32` is noted unhandled), and the implementation contains suspicious opcode/address details such as `case 0xec` for the documented `jmp rel32` form and the `rep; ret` check reading from `pc + 2`, both worth verifying during deeper study.
- Study note: `amd64_windows_init_abi_common` deliberately appends the SEH unwinder while still relying on earlier DWARF unwinders where available, so Windows unwinding precedence is intentionally mixed rather than SEH-only.

## `sources/binutils-gdb/gdb/amdgpu-tdep.c`
- Builds the AMDGPU `gdbarch` almost entirely from `amd-dbgapi` runtime metadata: registers, classes/reggroups, DWARF mappings, breakpoint encoding, disassembly, and architecture support checks.
- Key visible mechanisms are the overloaded `is_amdgpu_arch`, lazy `amdgpu_register_type`, `amdgpu_register_name` filtering based on current GPU wave, `amdgpu_dwarf_reg_to_regnum`, and `print_insn_amdgpu`.
- A substantial subsystem parses `AMD_DBGAPI_REGISTER_INFO_TYPE` strings into an internal type AST (`amd_dbgapi_register_type_*` hierarchy), then converts that into GDB `type *`; it supports integers, floats, doubles, vectors, code pointers, flags bitfields, and enums, with selftests covering flags/enums and vectors.
- Frame handling is intentionally minimal: `amdgpu_frame_unwind` mostly passes registers through unchanged and only gives inline frames synthetic IDs; full unwind fidelity is expected from DWARF2 when present.
- Integration depends heavily on `amd-dbgapi-target.h`, `amd-dbgapi` C API calls, GDB reggroups, producer detection for LLVM prologue skipping, and disassembler symbolization callbacks.
- Risks/study notes: `amdgpu_return_value_as_value` is a hard `gdb_assert_not_reached`, so inferior function return handling is not implemented here; many architecture-init paths abort on amd-dbgapi metadata failures; and non-wave contexts intentionally return empty register names to avoid duplicate-name breakage, which is correct but surprising during generic inspection.

## `sources/binutils-gdb/gdb/amdgpu-tdep.h`
- Defines the AMDGPU per-architecture state container `amdgpu_gdbarch_tdep` and hash/equality helpers for `amd_dbgapi_register_id_t`.
- `amdgpu_gdbarch_tdep` stores breakpoint bytes/size, amd-dbgapi register IDs/properties, name/type caches, DWARF-to-GDB regnum mapping, reverse regnum map, and register-class name mapping.
- The lazy `register_types` cache is important: entries start as `nullptr` and are materialized later because builtin type access is unsafe before full `gdbarch` initialization.
- Exposes only a small public surface: `is_amdgpu_arch` overloads and `get_amdgpu_gdbarch_tdep`, leaving most logic private to `amdgpu-tdep.c`.
- Study note: this header shows that AMDGPU support is intentionally metadata-driven rather than fixed-register-layout-driven, unlike the AMD64/ARC code in this subset.

## `sources/binutils-gdb/gdb/annotate.c`
- Implements GDB’s legacy annotation output mode, emitting `\032\032...` records that old frontends parse at `annotation_level` 1 or 2.
- Most functions are tiny emitters for debugger events, values, frames, arrays, displays, signals, and breakpoint tables; `annotate_source_line` is the main stateful helper because it queries `g_source_cache`, prints filename/line/char/pc, and updates the current source SAL.
- `annotate_breakpoints_invalid` and `annotate_frames_invalid` suppress repeated notifications until `annotate_display_prompt` resets the flags, with special handling for `PROMPT_BLOCKED`.
- Observer integration happens in `INIT_GDB_FILE (annotate)`, attaching breakpoint create/delete/modify observers plus `thread_exit` notification formatting.
- Dependencies span target terminal state management, UI prompt state, source cache, breakpoint observables, inferior/thread objects, and type introspection via `can_dereference`.
- Risks/study notes: this is compatibility code with deprecated hooks (`deprecated_annotate_signalled_hook`, `deprecated_annotate_signal_hook`) and intentionally odd behavior in `annotate_source_line` where annotation/state updates may silently not happen if source data is unavailable; consumers may depend on that inconsistency.

## `sources/binutils-gdb/gdb/annotate.h`
- Declares the public annotation API and documents the three annotation modes: normal (`0`), source-location only (`1`), and verbose machine-readable annotations (`2`).
- Exposes a large surface of event emitters used throughout GDB, plus the mutable global `annotation_level`.
- `annotate_source_line` is explicitly documented as conditionally emitting output and conditionally updating current source state; that caveat is part of the contract, not an accident.
- Includes a small RAII helper, `annotate_arg_emitter`, wrapping `annotate_arg_begin`/`annotate_arg_end`.
- Study note: the header makes clear this subsystem is frontend protocol glue, not core debugger logic; most behavior is formatting and event timing rather than target semantics.

## `sources/binutils-gdb/gdb/arc-linux-nat.c`
- Implements the native GNU/Linux ARC target by subclassing `linux_nat_target` as `arc_linux_nat_target`.
- Register access uses `PTRACE_GETREGSET`/`PTRACE_SETREGSET` for `NT_PRSTATUS` in `fetch_gregs`/`store_gregs`, and conditionally for `NT_ARC_V2` in `fetch_v2_regs`/`store_v2_regs` when host headers expose ARCv2 support.
- `fill_gregset`/`supply_gregset` and the FP no-op stubs are exported for `proc-service.c` / `libthread_db` style integration; `ps_get_thread_area` implements TLS lookup for thread debugging.
- `low_prepare_to_resume` is the key ARC-specific native workaround: it invalidates and rewrites PC in the regcache so GDB will force a write back, ensuring kernel `ERET` state is updated before resume.
- Dependencies include `linux-nat.h`, ptrace, ARC regset helpers from `arc-linux-tdep.c`, `arc-tdep.h`, and proc-service interfaces.
- Risks/study notes: ARCv2 register support is compile-time gated by host build headers, so debugger capability can vary by build environment; the forced-PC-write resume hack is necessary but fragile and signals a mismatch between architectural stop state and Linux resume semantics.

## `sources/binutils-gdb/gdb/arc-linux-tdep.c`
- Supplies GNU/Linux ARC OSABI behavior: signal trampoline recognition, Linux regset/core-note layouts, software single-step logic, breakpoint encoding, core-description selection, and SVR4/Linux shared-library integration.
- Two offset tables drive ABI mapping: `arc_linux_sc_reg_offsets` for `sigcontext` unwinding and `arc_linux_core_reg_offsets` for `.reg`/`NT_PRSTATUS`; both are tightly coupled to the ARC internal register numbering.
- `arc_linux_is_sigtramp` identifies the rt-sigreturn trampoline by raw instruction bytes with explicit endian conversion for ARC’s “middle-endian” code encoding; `arc_linux_sigcontext_addr` then hardcodes the `rt_sigframe` -> `ucontext` -> `sigcontext` layout.
- Single-step support is nontrivial: `arc_linux_software_single_step` handles ordinary control flow, delay slots via `BTA`, hardware loops via `LP_*` and `STATUS32.L`, and special libc atomic `LLOCK...SCOND` sequences via `handle_atomic_sequence`.
- Regset supply/collect helpers bridge core/native code and include the ARC-specific PC/ERET fixup: when collecting registers, PC is written into `ERET` because Linux resumes from `ERET`, not GDB’s pseudo stop PC.
- Risks/study notes: hardcoded signal-frame offsets are ABI assumptions that would break if kernel/user ABI changed; atomic stepping recognizes only a bounded heuristic pattern; and `arc_linux_iterate_over_regset_sections` always advertises `.reg-arc-v2`, so readers must tolerate absent/irrelevant content on non-ARCv2 targets.

## `sources/binutils-gdb/gdb/arc-linux-tdep.h`
- Declares the ARC/Linux regset bridge API used by both native ptrace code and core-file handling.
- `ARC_LINUX_SIZEOF_V2_REGSET` fixes the ARCv2 extra-regset size at three 32-bit registers (`R30`, `R58`, `R59`).
- The four supply/collect functions define the conversion boundary between raw Linux note payloads and GDB regcache state.
- Dependencies are minimal but important: `gdbarch.h`, `regset.h`, and the ARC register-size constant from `arc-tdep.h`.
- Study note: this header is the ABI seam between Linux kernel note layouts and ARC target logic.

## `sources/binutils-gdb/gdb/arc-newlib-tdep.c`
- Adds Newlib-specific ARC OSABI support, mainly by setting the `longjmp` PC slot index in `arc_gdbarch_tdep`.
- `arc_newlib_osabi_sniffer` recognizes Newlib binaries heuristically by the presence of a `.ivt` section from ARC libgloss `crt0.S`.
- `arc_newlib_init_osabi` sets `tdep->jb_pc = 18`, matching Newlib’s `setjmp.S` layout.
- Integration is lightweight: it registers an ELF-flavour OSABI sniffer plus the `GDB_OSABI_NEWLIB` init hook.
- Risks/study notes: OSABI detection is heuristic and section-name based, so nonstandard bare-metal layouts may be missed or misclassified; the jump-buffer offset is ABI-fragile and tied to external assembly.

## `sources/binutils-gdb/gdb/arc-tdep.c`
- This is the main ARC architecture implementation for GDB: register/target-description validation, call/return ABI, breakpoint encoding, prologue analysis, normal and sigtramp unwinding, disassembly glue, longjmp support, and architecture registration.
- A major visible design choice is that internal GDB regnums mirror architectural register numbers; this simplifies instruction/prologue analysis and is reflected in feature tables such as `arc_v1_core_reg_feature`, `arc_v2_core_reg_feature`, and `arc_common_aux_reg_feature`.
- Prologue/unwind logic is the core complexity: `arc_analyze_prologue` symbolically tracks register values (`pv_t`) and stack stores, `arc_is_in_prologue` recognizes specific save/setup patterns including `PUSH`, `STORE`, `SUB`, `MOVE`, and `ENTER_S`, and `arc_make_frame_cache` converts those findings into saved-register addresses for the fallback unwinder.
- Control-flow helpers such as `arc_insn_get_branch_target`, `arc_insn_get_linear_next_pc`, and `arc_write_pc` encode ARC-specific semantics including delay slots, `STATUS32.DE`, `BLINK`, and unsupported `JLI`/`EI` cases.
- `arc_gdbarch_init` wires the entire architecture together: data model, register numbering, dummy call/code hooks, return conventions, DWARF unwind init, fallback unwinders, OSABI-specific overrides, target-description usage, and disassembler CPU-option selection.
- Integration dependencies are broad: libopcodes ARC disassembly, target descriptions, DWARF2 frame code, trad-frame, ELF/BFD machine IDs, OSABI hooks, and ARC feature descriptions from `arch/arc.h`.
- Risks/study notes: several behaviors are heuristic or partial by design, including prologue recognition stopping at the first unknown instruction, no support for GCC millicode save helpers, unsupported `JLI/EI` branch decoding, and a global `arc_disassembler_options` string shared across architectures; this file is the best place to study ARC architectural assumptions and fallback behavior when debug info is absent.

## `sources/binutils-gdb/gdb/arc-tdep.h`
- Defines ARC’s internal register numbering, architecture constants, target-dependent state, and shared helper APIs used by Linux/Newlib/native code.
- `enum arc_regnum` is central: it keeps GDB regnums aligned with hardware numbering, includes pseudo/non-real slots like `ARC_RESERVED_REGNUM` and `ARC_LIMM_REGNUM`, and appends AUX registers such as `PC`, `STATUS32`, `LP_*`, `BTA`, and `ERET`.
- `arc_gdbarch_tdep` stores OS/environment-specific state layered on top of the core ARC architecture: `jb_pc`, hardware-loop presence, sigtramp detector, sigcontext locator, and signal-context register offsets.
- Inline helpers distinguish ARC600/700/ARCv2 and HS/EM subfamilies, which other files use to select breakpoints, disassembly behavior, and register availability.
- Study note: this header is the semantic backbone for the ARC subset; most other ARC files are thin OS/native layers built on these register numbers and `arc_gdbarch_tdep` fields.
