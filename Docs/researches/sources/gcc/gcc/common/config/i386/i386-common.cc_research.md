# Research: sources/gcc/gcc/common/config/i386/i386-common.cc

## Purpose
This file is the shared x86 common target implementation for ISA option implication/rollback, optimization defaults, split-stack support checks, unwind-policy selection, and CPU-name tables used by option parsing and backend selection.

## Important APIs/Data Structures
The dominant API is `ix86_handle_option`, backed by a large set of `OPTION_MASK_ISA_*_SET` and `OPTION_MASK_ISA_*_UNSET` macros that encode feature implication graphs. Other important entry points are `set_malign_value`, `ix86_option_optimization_table`, `ix86_option_init_struct`, `ix86_supports_split_stack`, and `i386_except_unwind_info`. Important data tables are `processor_names[]` and `processor_alias_table[]`, which map user-visible CPU names to backend processor types, flags, builtin CPU ids, and dispatch priorities.

## Control Flow
`ix86_handle_option` is a large switch over decoded `-m...` options. Each case either enables an ISA and all of its prerequisites, or disables an ISA and all dependents, while recording the explicitness bits used later by backend logic. Special cases include `-mgeneral-regs-only`, which strips MMX/SSE/x87 capability while preserving some GPR-only instructions that were implicitly inherited, and obsolete `-malign-*` options, which are converted into string-valued `-falign-*` settings after validation. The initialization hook applies Darwin-specific errno-math defaults and sets sentinel values for PCC struct return and asynchronous unwind tables. `ix86_supports_split_stack` checks platform and assembler constraints. The unwind hook prefers configured SJLJ, then 64-bit Windows SEH when applicable, then DWARF2, then SJLJ fallback.

## Dependencies
The file depends on a large x86 macro environment from `tm.h` and related headers, including option masks, feature predicates, ABI selectors, and split-stack capability macros. It also depends on processor/builtin enums defined in `i386-cpuinfo.h`.

## Integration Points
This file sits directly in the generic GCC option pipeline via `targetm_common`. Later x86 backend code consumes the ISA flag fields and explicitness masks that this hook populates, while driver and attribute code rely on the processor-name and alias tables.

## Risks
The feature implication graph is dense and easy to break. A wrong `_SET` or `_UNSET` mask can silently enable unsupported instructions or fail to clear dependent ISAs. The file also mixes user-facing compatibility behavior, ABI-sensitive unwind selection, and historical alias mapping, so regressions here can surface as miscompiles, wrong dispatch, or unexpected option semantics.

## Test/Build Signals
This file should be covered by extensive x86 option tests, builtin CPU name tests, split-stack diagnostics, and exception-model checks. Compile-time signals include consistency between `processor_names` and `PROCESSOR_max`, enforced by the local `STATIC_ASSERT`.
