## `sources/binutils-gdb/gdb/loongarch-linux-tdep.c`

- Purpose: Linux/LoongArch OS-ABI layer for GDB. It bridges kernel/core-file register layouts, signal trampolines, syscall decoding, and process-record integration onto the generic LoongArch architecture support from `loongarch-tdep.*`.
- Important symbols:
  - `loongarch_*regset` objects plus `supply_*` / `fill_*` helpers map ELF gregset/fpregset/LSX/LASX/LBT note payloads into GDB’s `regcache`.
  - `loongarch_linux_rt_sigframe_init` and `loongarch_linux_rt_sigframe` describe Linux `rt_sigreturn` trampoline unwinding using fixed offsets in the signal frame.
  - `loongarch_iterate_over_regset_sections` advertises core-file sections: `.reg`, `.reg2`, `.reg-loongarch-lsx`, `.reg-loongarch-lasx`, `.reg-loongarch-lbt`.
  - `loongarch_linux_get_syscall_number` reads syscall ID from `a7`; `loongarch_linux_syscall_next_pc` handles normal syscalls and special `rt_sigreturn`.
  - `loongarch_canonicalize_syscall` is the large native-LoongArch-to-GDB syscall mapping table used by process record.
  - `init_loongarch_linux_record_tdep` hard-codes Linux ABI structure sizes and ioctl/fcntl constants for reversible debugging.
- Dependencies: relies on register-number/constants from `loongarch-tdep.h`, syscall enums from `arch/loongarch-syscall.h`, Linux ABI helpers (`linux_init_abi`, `record_linux_system_call`, SVR4/glibc solib hooks), trap/unwind infrastructure, and XML syscall descriptions.
- Integration role: `loongarch_linux_init_abi` installs Linux-specific behavior into `gdbarch`: solib ops, resolver skipping, TLS fetch, signal unwinder, regset iteration, syscall XML file, syscall-number extraction, and process-record hooks.
- Risks:
  - Signal-frame offsets and many ABI structure sizes are literal constants; kernel ABI drift would silently break unwinding or record/replay accuracy.
  - Regset layout code assumes register numbering and contiguous packing exactly match kernel note formats.
  - Unsupported syscalls are explicitly mapped to `gdb_sys_no_syscall`, limiting replay coverage.
- Study notes: this file is the OS boundary. Compare it with `loongarch-tdep.c` to separate “ISA/ABI calling convention logic” from “Linux kernel/core-file/process-record plumbing”.

## `sources/binutils-gdb/gdb/loongarch-tdep.c`

- Purpose: core LoongArch target-dependent implementation for GDB: instruction decoding, prologue analysis, frame unwinding, software single-step, calling convention, return-value ABI, target-description validation, register grouping, and instruction/process recording.
- Important symbols:
  - Frame handling: `loongarch_frame_cache`, `loongarch_scan_prologue`, `loongarch_frame_unwind`, `loongarch_frame_base`.
  - Single-step / control flow: `loongarch_next_pc`, `loongarch_deal_with_atomic_sequence`, `loongarch_software_single_step`; explicitly avoids placing breakpoints inside LL/SC sequences.
  - Calling convention: `loongarch_push_dummy_call`, plus helpers `pass_in_gar`, `pass_in_far`, `pass_on_stack`, `compute_struct_member`, `struct_member_info`.
  - Return ABI: `loongarch_return_value`.
  - Architecture bootstrap: `loongarch_features_from_bfd`, `loongarch_find_default_target_description`, `loongarch_gdbarch_init`.
  - Process record: `loongarch_process_record` and the many per-instruction recording helpers (`*_store_insn`, `*_atomic_access_insn`, `*_syscall_insn`, etc.).
- Dependencies: uses LoongArch opcode/decoder helpers from `arch/loongarch-insn.h` and `opcode/loongarch.h`, GDB frame/prologue/value/record subsystems, and Linux-specific syscall recording callback supplied via `loongarch_gdbarch_tdep`.
- Integration role:
  - Builds the base `gdbarch` for `bfd_arch_loongarch`.
  - Validates target descriptions for base/FPU/LSX/LASX/LBT features and allocates register numbers accordingly.
  - Exposes hooks later specialized by `loongarch-linux-tdep.c` through `gdbarch_init_osabi`.
- Risks:
  - ABI passing/return logic is dense and branch-heavy, especially for structs/complex/varargs/long double; subtle mismatches here would affect inferior calls and expression evaluation.
  - Prologue analysis recognizes a narrow set of patterns; unusual compiler output may degrade unwinding.
  - Process record support is instruction-class based and partial; unsupported instructions surface as runtime record failures.
  - Some helpers assume all LoongArch code is little-endian and instruction lengths/encodings are stable.
- Study notes:
  - The file has three large themes: unwinding, ABI marshaling, and process record. Reading in that order is easier than top-to-bottom.
  - `loongarch_gdbarch_init` is the central map of what GDB considers mandatory LoongArch architectural features.

## `sources/binutils-gdb/gdb/loongarch-tdep.h`

- Purpose: shared LoongArch target-dependent declarations between base and Linux-specific implementations.
- Important symbols:
  - Extern `regset` declarations for general, FP, LSX, LASX, and LBT register note handlers.
  - `struct loongarch_gdbarch_tdep`, extending `gdbarch_tdep_base` with:
    - `abi_features`
    - `loongarch_syscall_record` callback
    - `syscall_next_pc` callback
  - `loongarch_process_record` declaration.
- Dependencies: includes `gdbarch.h`, LoongArch architectural constants/types, ELF/opcode headers, and `regset.h`.
- Integration role: defines the minimal private ABI between `loongarch-tdep.c` and `loongarch-linux-tdep.c`; Linux code fills callback pointers, base ISA code consumes them.
- Risks: the tdep callback interface is small but critical; null or mismatched callback setup would affect syscall stepping and process record.
- Study notes: use this header as the index for cross-file coupling. The `tdep` struct shows exactly which behaviors the Linux layer overrides.

## `sources/binutils-gdb/gdb/m2-exp.h`

- Purpose: Modula-2 expression-operation node definitions for the newer expression engine.
- Important symbols:
  - External evaluators `eval_op_m2_high` and `eval_op_m2_subscript`.
  - `expr::m2_unop_high_operation` for Modula-2 `HIGH`.
  - `expr::m2_binop_subscript_operation` for Modula-2 subscripting.
- Dependencies: built on `expop.h` tuple-based operation framework and the evaluator functions implemented in `m2-lang.c`.
- Integration role: parser-produced AST nodes call back into Modula-2-specific semantic helpers while still fitting the generic expression opcode system (`UNOP_HIGH`, `BINOP_SUBSCRIPT`).
- Risks: semantics are split between inline node evaluation and out-of-line helpers; changes to coercion or unbounded-array rules must stay aligned with `m2-lang.c`.
- Study notes: this file is thin but shows where Modula-2 diverges from generic expression behavior: `HIGH` and subscript semantics are language-defined, not reused from C.

## `sources/binutils-gdb/gdb/m2-lang.c`

- Purpose: runtime Modula-2 language support: expression helpers, language registration details, character/string printing behavior, and per-architecture builtin type initialization.
- Important symbols:
  - `eval_op_m2_high`: handles `HIGH`, including Modula-2 unbounded arrays represented as structs with `_m2_high`.
  - `eval_op_m2_subscript`: supports normal arrays and synthetic unbounded-array layout via `_m2_contents`.
  - `m2_language::language_arch_info`: registers primitive types and bool/string traits.
  - `m2_wchar_printer`: custom printer that preserves historical `\e` escape handling.
  - `build_m2_types` / `builtin_m2_type`: lazily allocate builtin Modula-2 types per `gdbarch`.
- Dependencies: expression/value/type/language infrastructure, `m2-exp.h`, `m2-lang.h`, character printing, and helpers from other M2 files such as `m2_is_unbounded_array`.
- Integration role: supplies the executable semantics for the AST nodes in `m2-exp.h` and populates the `m2_language` singleton’s architecture-specific type table.
- Risks:
  - Unbounded-array handling depends on exact field names `_m2_contents` and `_m2_high`.
  - `EVAL_AVOID_SIDE_EFFECTS` path for `HIGH` returns the operand directly, which is conservative but not a fully computed value.
- Study notes: this is the semantic core of Modula-2 support; pretty-printing lives elsewhere (`m2-typeprint.c`, `m2-valprint.c`).

## `sources/binutils-gdb/gdb/m2-lang.h`

- Purpose: public declarations for Modula-2 language support within GDB.
- Important symbols:
  - Type-printing/exported helpers: `m2_print_type`, `m2_is_long_set`, `m2_is_unbounded_array`, `get_long_set_bounds`.
  - `builtin_m2_type` struct describing architecture-specific pervasive types.
  - `m2_language` class, overriding parser, printing, typedef formatting, string detection, array semantics, and default range-checking policy.
- Dependencies: forward declarations for parser/type printing and base `language_defn` API.
- Integration role: ties together parser, value printing, type printing, and language traits so the rest of GDB can treat Modula-2 as a first-class language.
- Risks: several key methods are declared here but defined elsewhere; inconsistent behavior across files would be user-visible in printing/evaluation.
- Study notes: read this header first when navigating the M2 support set; it gives the feature surface before the implementation details.

## `sources/binutils-gdb/gdb/m2-typeprint.c`

- Purpose: Modula-2 type pretty-printer, including special cases for sets and unbounded arrays encoded as structs.
- Important symbols:
  - `m2_print_type` dispatcher over GDB `type_code`.
  - Specialized printers: `m2_array`, `m2_pointer`, `m2_ref`, `m2_procedure`, `m2_range`, `m2_enum`, `m2_record_fields`.
  - Structural recognizers: `m2_is_long_set`, `m2_is_long_set_of_type`, `m2_is_unbounded_array`, `m2_unbounded_array`.
  - `m2_language::print_typedef` for Modula-2 syntax.
- Dependencies: GDB type/value/printing infrastructure, CLI styling, `m2-lang.h`, and generic helpers like `print_type_scalar`.
- Integration role: converts internal GDB type models into Modula-2 source-like syntax, including compiler-specific encodings:
  - long sets as consecutive anonymous `SET` fields in a struct
  - unbounded arrays as two-field structs with `_m2_contents` and `_m2_high`
- Risks:
  - Long-set and unbounded-array detection is pattern-based and naming-sensitive.
  - Some printers intentionally simplify or omit low-level layout details, especially packed fields and unions.
  - `m2_get_discrete_bounds` works around signed `CHAR` behavior locally instead of centrally.
- Study notes: the file is partly formatter, partly schema recognizer. The recognizers are reused by value printing and expression evaluation.

## `sources/binutils-gdb/gdb/m2-valprint.c`

- Purpose: Modula-2 value pretty-printer, including sets, long sets, strings, pointers, unbounded arrays, and record/union display.
- Important symbols:
  - `get_long_set_bounds` shared helper for long-set range discovery.
  - `m2_print_long_set` renders packed long-set struct representations as `{a, b..c}`.
  - `m2_print_unbounded_array` dereferences `_m2_contents` and `_m2_high` to print array contents plus `HIGH`.
  - `print_unpacked_pointer` and `print_variable_at_address` customize pointer display.
  - `m2_language::value_print_inner` is the main dispatcher for runtime values.
- Dependencies: generic value printing, type printing, language support, target memory access, `m2-lang.h`, and C++/generic field printers.
- Integration role: supplies the Modula-2-specific runtime display layer complementary to `m2-typeprint.c`. It recognizes the same structural encodings for long sets and unbounded arrays.
- Risks:
  - Pointer printing mixes raw address display, function-pointer symbolization, and string dereference heuristics; behavior depends on type/format flags.
  - Unbounded-array printing trusts `_m2_high` and pointer contents from inferior memory.
  - Long-set printing iterates bit-by-bit across computed bounds; malformed type metadata can trigger errors.
- Study notes: `m2-typeprint.c` explains what a type looks like; this file shows how values stored with those encodings are reconstructed for display.

## `sources/binutils-gdb/gdb/m32c-tdep.c`

- Purpose: full target-dependent support for Renesas M32C/M16C in GDB: type model, raw/pseudo register architecture, prologue analysis, unwinding, inferior calls, return ABI, trampolines, and address/pointer conversion quirks.
- Important symbols:
  - `m32c_gdbarch_tdep` stores register tables, DWARF mappings, architecture-specific types, and ABI sizes.
  - Register-construction helpers/macros (`R`, `RBD`, `CB`, `CHL`, `CCAT`, etc.) plus read/write backends (`m32c_raw_*`, `m32c_banked_*`, `m32c_part_*`, `m32c_cat_*`, `m32c_r3r2r1r0_*`).
  - `make_types` and `make_regs` build the architecture-specific type/register model, including banked registers and DMA/system reggroups.
  - Prologue/unwind pipeline: `m32c_analyze_prologue`, `m32c_skip_prologue`, `m32c_frame_base`, `m32c_prev_register`, `m32c_unwind`.
  - Inferior-call ABI: `m32c_push_dummy_call`, `m32c_return_value`.
  - Trampoline/pointer handling: `m32c_skip_trampoline_code`, `m32c_m16c_address_to_pointer`, `m32c_m16c_pointer_to_address`.
- Dependencies: simulator register numbers from `sim/sim-m32c.h`, GDB frame/prologue/value/regcache/objectfile infrastructure, and architecture metadata from `gdbarch`.
- Integration role:
  - Creates `gdbarch` instances for both `bfd_mach_m16c` and `bfd_mach_m32c`.
  - Encodes notable hardware/ABI quirks: banked registers, mixed-width code/data addresses, m16c function trampolines, custom DWARF cooked-register mapping, and nonstandard save/restore grouping.
- Risks:
  - Register model is highly synthetic: many cooked registers depend on correct bank-selection and partial-register composition.
  - Prologue analyzer simulates instruction effects with partial opcode coverage; unfamiliar compiler sequences may unwind poorly.
  - M16C address/pointer conversion depends on `.plt` trampoline symbols; missing symbols degrade function-pointer fidelity and trigger warnings.
  - Return-value handling for larger scalars relies on a `mem0` symbol convention rather than pure register ABI.
- Study notes:
  - This file is organized around architecture subsystems: types/registers, prologue/unwind, calls/returns, trampoline/address fixes.
  - The pseudo-register machinery is the distinctive part; understanding `m32c_reg` and its read/write function pointers unlocks most of the rest.
