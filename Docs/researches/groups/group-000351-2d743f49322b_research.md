## `sources/binutils-gdb/gdb/run-on-main-thread.c`
- Purpose: implements a small main-thread dispatch queue for GDB. Worker threads enqueue `std::function<void()>` callbacks; the event loop wakes via `serial_event` and runs them on the main thread.
- Important symbols:
  - `runnable_event`: eventfd-like wakeup source created by `make_serial_event()`.
  - `runnables`: global queue of pending callbacks.
  - `runnable_mutex`: protects both the queue and event handling state.
  - `main_thread_id`, `main_thread_id_initialized`: lazily capture the thread id used by `is_main_thread()`.
  - `run_events(...)`: drains `runnables` by `std::move`, clears the event first, and executes callbacks outside the lock.
  - `run_on_main_thread(...)`: enqueue + `serial_event_set`.
- Dependencies/integration:
  - Hooks into GDB’s event loop with `add_file_handler(serial_event_fd(...), run_events, ...)`.
  - Uses GDB exception hierarchy to suppress most callback failures while propagating forced quit.
  - `SCOPE_EXIT { reinstall_readline_callback_handler_cleanup (); }` shows integration with interactive prompt/readline state.
  - Final cleanup clears pending callbacks before extension language teardown.
- Risks:
  - `is_main_thread()` uses unsynchronized lazy init; correctness assumes first call happens on the real main thread before concurrency matters.
  - Callback exceptions other than forced quit are swallowed, so failures can be silent.
  - Global queue/event lifetime is tightly coupled to `INIT_GDB_FILE`; misuse before init would be unsafe.
- Study notes: key design point is “hold lock only for queue transfer / event clear, never while running callbacks”, which avoids deadlocks and supports reentrant posting.

## `sources/binutils-gdb/gdb/run-on-main-thread.h`
- Purpose: public interface for the main-thread runnable facility.
- Important symbols:
  - `run_on_main_thread(std::function<void ()> &&)`: asynchronous post API.
  - `is_main_thread()`: thread identity check.
- Dependencies/integration:
  - Minimal header; only requires `<functional>`.
  - Implemented by `run-on-main-thread.c`, intended for other GDB subsystems that must marshal work onto the UI/event-loop thread.
- Risks:
  - API contract is intentionally small; ordering, completion, and error propagation semantics are not expressed here.
- Study notes: this header is purely a dispatch boundary, not a futures/promises abstraction.

## `sources/binutils-gdb/gdb/rust-exp.h`
- Purpose: declares Rust-specific expression operations layered onto GDB’s generic expression-operation framework.
- Important symbols:
  - `eval_op_rust_complement`, `eval_op_rust_array`: helper evaluators bound into template aliases.
  - `rust_unop_compl_operation`, `rust_array_operation`: opcode-specialized aliases.
  - Rust-specific operation classes: `rust_unop_ind_operation`, `rust_subscript_operation`, `rust_unop_addr_operation`, `rust_range_operation`, `rust_struct_anon`, `rust_structop`, `rust_aggregate_operation`, `rust_parenthesized_operation`.
- Dependencies/integration:
  - Built on `expop.h` abstractions like `unop_operation`, `binop_operation`, `tuple_holding_operation`, `structop_base_operation`.
  - This header is the shared contract between Rust parser (`rust-parse.c`) and evaluator/printer logic (`rust-lang.c`).
- Risks:
  - Several operations depend on runtime type inspection and `dynamic_cast` (`rust_unop_addr_operation` special-cases subscript slicing).
  - `rust_parenthesized_operation` deliberately lies about `opcode()` (`UNOP_PLUS`) to avoid introducing a dedicated opcode.
- Study notes: the interesting boundary is that parsing creates these operation nodes, but real Rust semantics are implemented later in `evaluate()` overrides.

## `sources/binutils-gdb/gdb/rust-lang.c`
- Purpose: core Rust language support for GDB: type classification, slice/enum interpretation, Rust-specific value printing, type printing, primitive type registration, symbol lookup behavior, and evaluation of Rust expression ops declared in `rust-exp.h`.
- Important symbols/configuration:
  - Type predicates/helpers: `rust_tuple_type_p`, `rust_tuple_struct_type_p`, `rust_slice_type_p`, `rust_range_type_p`, `rust_inclusive_range_type_p`, `rust_u8_type_p`, `rust_chartype_p`, `rust_enum_p`, `rust_empty_enum_p`, `rust_enum_variant`.
  - Slice machinery: `rewrite_slice_type`, `convert_slice`, `rust_array_like_element_type`, `rust_slice_type`, `rust_slice_to_array`.
  - Trait-object handling: `rust_get_trait_object_pointer` rewrites fat pointer values using `SYMBOL_RUST_VTABLE`.
  - Printing: `rust_wchar_printer`, `rust_language::printstr`, `value_print_inner`, `value_print`, `val_print_slice`, `val_print_struct`, `print_enum`, `print_type`.
  - Expression op evaluation implementations in `namespace expr`: range construction, Rust indexing/slicing, dereference, tuple-field access, struct field access, aggregate init, Rust method-call lookup.
  - Language registration: `language_arch_info` adds Rust primitive types and `&str`.
- Dependencies/integration:
  - Deeply integrated with GDB type/value APIs (`struct type`, `value`, `resolve_dynamic_type`, `value_struct_elt`, `value_at_lazy`, `type_print`, `generic_value_print`, `call_function_by_hand`).
  - Depends on Rust DWARF conventions being approximated by name/shape heuristics rather than explicit Rust metadata.
  - Works with parser-created ops from `rust-exp.h`.
- Risks:
  - Many Rust concepts are inferred heuristically from type names/field names (`"&str"`, `"data_ptr"/"length"`, `"::Range"`, tuple fields named `"__0"`/`"0"`), so compiler/debug-info changes can break behavior.
  - Method call support is intentionally approximate: deref semantics are not fully implemented and method lookup is simple `Type::method` symbol lookup.
  - Slice conversion allocates inferior memory for synthesized range/slice/aggregate values; debugger-side synthetic values depend on target memory operations.
  - Some semantics are explicitly incomplete or approximate, e.g. aggregate copy semantics and pointer/reference distinction in type printing.
- Study notes:
  - `convert_slice` is central: Rust unsized/fat-pointer slice values are normalized into array-like `value`s so the generic printer/evaluator can reuse existing machinery.
  - `value_print_inner` contains most user-visible Rust formatting behavior, including `b"..."`, `&str`, unit `()`, enums, tuple structs, and empty arrays.

## `sources/binutils-gdb/gdb/rust-lang.h`
- Purpose: declares the Rust language definition class and Rust-language helper APIs.
- Important symbols:
  - Helpers: `rust_tuple_type_p`, `rust_tuple_struct_type_p`, `rust_crate_for_block`, `rust_last_path_segment`, `rust_slice_type`, `rust_slice_to_array`.
  - `class rust_language : public language_defn`: overrides parsing, symbol lookup, printing, string/array classification, watch expression generation, type printing, and architecture-specific primitive setup.
- Dependencies/integration:
  - Depends on `language.h`, `value.h`, `c-lang.h`, `demangle.h`.
  - `sniff_from_mangled_name` / `demangle_symbol` use `rust_demangle`.
  - `watch_location_expression` emits Rust syntax for a mutable raw-pointer dereference.
- Risks:
  - Public comments already hint at DWARF gaps and synthesized types (`rust_slice_type`).
  - Some behavior is declared here but implemented with heuristics in `rust-lang.c`.
- Study notes: this is the contract that installs Rust as a first-class GDB language, not just a parser/printer add-on.

## `sources/binutils-gdb/gdb/rust-parse.c`
- Purpose: Rust expression parser and lexer for GDB, including self-tests for lexing.
- Important symbols/configuration:
  - `number_regex_text` / `number_regex`: regex-driven numeric lexer supporting Rust integer bases, separators, float forms, and suffixes.
  - Token model: `enum token_type`, `identifier_tokens`, `operator_tokens`.
  - `rust_parser`: stateful parser around `parser_state`, with lexing helpers, Pratt/precedence binary parser (`parse_binop`), type parser, path parser, and atom/suffix parsing.
  - Key parse routines: `parse_array`, `parse_struct_expr`, `parse_range`, `parse_addr`, `parse_field`, `parse_index`, `parse_call`, `parse_type`, `parse_path`, `parse_string`, `parse_tuple_struct`, `parse_path_expr`.
  - Completion support: `COMPLETE` token plus `completion_op`.
  - `INIT_GDB_FILE (rust_exp)`: compiles number regex and registers lexer self-tests.
- Dependencies/integration:
  - Produces operation trees from `rust-exp.h` and generic expression ops.
  - Uses `rust_lang` helpers for name resolution and type lookup.
  - Integrates with GDB completion and parser-state infrastructure (`mark_struct_expression`, `push_dollar`, `block_tracker`).
- Risks:
  - Parser coverage is intentionally partial: tuple expressions are explicitly unsupported.
  - Path/type parsing contains Rust-vs-GDB extensions and approximations, e.g. `extern` to bypass current crate prefixing.
  - Number handling includes nontrivial corner cases (`23.` vs `23.g()`), implemented through regex plus post-fixup.
  - String/char lexing is strict and will throw on malformed escapes; behavior depends on charset conversion helpers.
- Study notes:
  - `parse_path` is the key Rust namespace adapter: it rewrites `self::`, `super::`, leading `::`, and generic arguments into lookup names GDB can resolve.
  - Self-tests are valuable because much of the complexity lives in lexing, not grammar reduction.

## `sources/binutils-gdb/gdb/rx-tdep.c`
- Purpose: Renesas RX target-dependent GDB backend covering register layout, prologue analysis, frame unwinding, ABI argument/return handling, breakpoint encoding, DWARF register mapping, and gdbarch initialization.
- Important symbols/configuration:
  - RX register numbers/constants: `RX_SP_REGNUM`, `RX_FP_REGNUM`, `RX_PC_REGNUM`, etc.
  - `rx_gdbarch_tdep`: stores ELF multilib flags and PSW/FPSW type slots.
  - `rx_prologue`: analysis result with frame type, frame size, frame-pointer use, saved-register offsets, and `prologue_end`.
  - Prologue engine: `rx_analyze_prologue`, `check_for_saved`, `rx_get_opcode_byte`.
  - Frame handling: `rx_frame_type`, `rx_frame_base`, `rx_frame_prev_register`, sniffers/unwinders for normal vs exception frames.
  - Call ABI: `rx_push_dummy_call`, `rx_return_value`.
  - Architecture init: `rx_gdbarch_init`.
- Dependencies/integration:
  - Uses RX opcode decoder (`opcode/rx.h`, `rx_decode_opcode`) and `prologue-value` symbolic execution (`pv_t`, `pv_area`) to infer saves and stack layout.
  - Consumes ELF `e_flags` to pick double/long-double size.
  - Registers unwinders before/after DWARF unwinders to cover exception frames specially.
  - Uses generated target description `features/rx.c`.
- Risks:
  - Prologue analysis is pattern-based on a fixed set of instructions; unusual compiler output can stop analysis early or mis-size frames.
  - `rx_frame_type` scans until a return instruction and guesses frame class from `rts`/`rte`/`rtfi`; atypical control flow may confuse it.
  - Dummy-call ABI code contains many edge cases around varargs, struct returns, multi-register scalars, and alignment.
- Study notes:
  - The most important implementation idea is symbolic register/stack simulation rather than raw byte-pattern matching.
  - `rx_push_dummy_call` is the ABI reference point for inferior function calls under GDB.

## `sources/binutils-gdb/gdb/s12z-tdep.c`
- Purpose: S12Z target-dependent backend for GDB: register naming/types, prologue-based unwinding, breakpoint definition, return-value ABI, and a maintenance command for BDCCSR.
- Important symbols/configuration:
  - Register remapping: `reg_perm`, `inv_reg_perm`, because GDB register numbering differs from opcode enum ordering.
  - Prologue helpers: `mem_read_abstraction`, `push_pull_get_stack_adjustment`, `s12z_frame_cache`.
  - Frame unwinder: `s12z_frame_unwind` using `trad_frame_cache`.
  - CCW presentation: `ccw_bits`, `s12z_print_ccw_info`, custom `print_registers_info`.
  - ABI: `s12z_return_value`, `s12z_extract_return_value`.
  - Command hook: `show_bdccsr_command`.
- Dependencies/integration:
  - Uses S12Z decoder APIs (`decode_s12z`, operand classes from `opcodes/s12z-opc.h`) to interpret prologue instructions.
  - Hooks into gdbarch for register naming/types, prologue skipping, unwinding, return values, and breakpoint byte.
  - Explicitly avoids DWARF unwinder because producer CFI is said to be buggy.
- Risks:
  - Prologue analysis is heuristic and only tracks a limited instruction subset (`push`, `pull`, `lea`, some branch handling).
  - Register numbering indirection means mistakes in `reg_perm`/`inv_reg_perm` would be systemic.
  - Return-value handling only supports scalar-like values up to 4 bytes; larger/aggregate values fall back to struct convention.
- Study notes:
  - This file is a good example of a backend that relies on instruction decoding because debug/unwind metadata is unreliable.
  - CCW pretty-printing is user-facing polish layered on top of raw register access.

## `sources/binutils-gdb/gdb/s390-linux-nat.c`
- Purpose: native GNU/Linux backend for s390/s390x. Handles ptrace-based register access, regset probing, PER-based hardware watchpoints/breakpoints, target description selection, auxv parsing, and per-thread/process debug state.
- Important symbols/configuration:
  - `arch_lwp_info`: per-thread flag `per_info_changed`.
  - Regset capability flags: `have_regset_last_break`, `have_regset_system_call`, `have_regset_tdb`, `have_regset_vxrs`, `have_regset_gs`.
  - 32-on-64 register compatibility: `s390_64_regmap_gregset`, `s390_64_gregset`, `supply_gregset`, `fill_gregset`.
  - Ptrace helpers: `fetch_regs`, `store_regs`, `fetch_fpregs`, `store_fpregs`, `fetch_regset`, `store_regset`, `check_regset`.
  - PER hardware debug state: `watch_area`, `s390_debug_reg_state`, `s390_process_info`, `low_prepare_to_resume`, `stopped_by_watchpoint`.
  - Target class: `s390_linux_nat_target`.
- Dependencies/integration:
  - Extends `linux_nat_target`.
  - Shares regset definitions and target descriptions from `s390-linux-tdep.[ch]`.
  - Uses Linux ptrace interfaces including `PTRACE_GETREGSET`, `PTRACE_PEEKUSR_AREA`, and S390-specific PER structures from kernel headers.
  - Uses Linux HWCAP and regset probing to choose the target description at runtime.
- Risks:
  - Hardware watchpoint/breakpoint support is process-global state tracked manually; bugs in add/remove bookkeeping can desynchronize PER programming.
  - `remove_hw_breakpoint` loop condition is visibly suspicious: `for (ix = 0; state->break_areas.size (); ix++)` does not compare `ix` to size, so termination depends on early return and could read out of bounds.
  - Regset availability is global static state, so assumptions rely on current inferior/host context being stable.
  - PER handling disables hardware breakpoints while single-stepping; behavior depends on subtle kernel interactions.
- Study notes:
  - The core architectural trick is mapping GDB watchpoints/breakpoints onto S390 PER ranges rather than discrete debug registers.
  - Runtime target-description selection is capability-driven, combining ptrace regset support and HWCAP feature bits.

## `sources/binutils-gdb/gdb/s390-linux-tdep.c`
- Purpose: GNU/Linux target-dependent layer for s390/s390x above the generic s390 backend. Provides regset definitions for core/native use, Linux sigtramp unwinding, syscall decoding/recording, TLS DTV lookup, OSABI init, and process-record sizing tables.
- Important symbols/configuration:
  - Register-set maps and exported `regset`s: `s390_gregset`, `s390_fpregset`, `s390_last_break_regset`, `s390x_last_break_regset`, `s390_system_call_regset`, `s390_tdb_regset`, `s390_vxrs_*`, `s390_gs*`.
  - `s390_supply_tdb_regset`: invalidates TDB registers unless format byte is valid.
  - Core-note iteration: `s390_iterate_over_regset_sections`.
  - Core-description detection: `s390_core_read_description`.
  - Sigtramp unwinder: `s390_sigtramp_p`, `s390_sigtramp_frame_unwind_cache`, `s390_sigtramp_frame_unwind`.
  - Syscall support: `s390_linux_get_syscall_number`, `s390_canonicalize_syscall`, `s390_linux_syscall_record`.
  - Process record config: `s390_init_linux_record_tdep`.
  - TLS: `s390_linux_get_tls_dtv_addr`.
  - ABI init: `s390_linux_init_abi_any`, `_31`, `_64`.
- Dependencies/integration:
  - Shared by native code and core-file handling; header exports regsets and target descriptions.
  - Integrates with solib/tls (`svr4_tls_*`), reverse execution (`linux-record`, `record-full`), OSABI registration, and Linux syscall XML tables.
  - Includes generated target descriptions for multiple s390 feature combinations.
- Risks:
  - Several behaviors depend on exact Linux kernel/user ABI layouts: sigframe offsets, regset note sizes, TCB/DTV layout, syscall numbering/canonicalization.
  - Syscall canonicalization is a large manual mapping table; omissions or kernel drift affect reverse execution/recording correctness.
  - Core description inference combines note presence and HWCAP; mismatches in incomplete core files can select the wrong target description.
- Study notes:
  - This file is the architectural hub tying together native ptrace, core files, process record/replay, TLS, and Linux signal/syscall conventions.
  - The sigtramp unwinder is explicit layout decoding, not CFI-driven.

## `sources/binutils-gdb/gdb/s390-linux-tdep.h`
- Purpose: declarations for Linux-specific s390 regset helpers, section sizes, register-class macros, and exported target descriptions.
- Important symbols/configuration:
  - Register-class macros: `S390_IS_GREGSET_REGNUM`, `S390_IS_FPREGSET_REGNUM`, `S390_IS_TDBREGSET_REGNUM`.
  - Core-note sizes: `s390_sizeof_gregset`, `s390x_sizeof_gregset`, `s390_sizeof_fpregset`, `s390_sizeof_tdbregset`.
  - Extern regsets and target-description objects for all supported Linux feature combinations.
- Dependencies/integration:
  - Consumed by both native backend (`s390-linux-nat.c`) and Linux tdep implementation (`s390-linux-tdep.c`).
  - Depends on `gdbsupport/tdesc.h` for `const_target_desc_up`.
- Risks:
  - The size constants are ABI-critical; mismatch would break regset/core-note parsing.
- Study notes: this header is the narrow shared ABI surface for Linux-specific s390 register-set and target-description plumbing.
