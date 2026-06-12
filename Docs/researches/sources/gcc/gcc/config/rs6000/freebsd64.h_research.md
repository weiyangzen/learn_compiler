# Research: sources/gcc/gcc/config/rs6000/freebsd64.h

## Purpose
This header defines the 64-bit-capable RS/6000 FreeBSD target layer. It extends the basic FreeBSD PowerPC configuration with bi-arch 32/64-bit behavior, ELFv1/ELFv2 ABI handling, assembler and linker spec multiplexing, record-layout rules, EH encoding, TOC section policy, and profiling/runtime details.

## Important APIs/Data Structures
- Mode-selection and ABI macros include `TARGET_64BIT`, `TARGET_AIX`, `TARGET_USES_LINUX64_OPT`, `TARGET_CMODEL`, `SET_CMODEL`, `RS6000_ABI_NAME`, `ELFv2_ABI_CHECK`, and `OS_MISSING_POWERPC64`.
- CPU defaults are set by `PROCESSOR_DEFAULT` and `PROCESSOR_DEFAULT64`.
- Driver specs `ASM_SPEC`, `ASM_SPEC32`, `ASM_SPEC64`, `ASM_SPEC_COMMON`, `LINK_OS_FREEBSD_SPEC`, `LINK_OS_FREEBSD_SPEC32`, `LINK_OS_FREEBSD_SPEC64`, and `SUBSUBTARGET_EXTRA_SPECS` switch assembler and linker behavior on `-m32` versus `-m64`.
- ABI/layout hooks include `SIZE_TYPE`, `PTRDIFF_TYPE`, `ROUND_TYPE_ALIGN`, `AGGREGATE_PADDING_FIXED`, `AGGREGATES_PAD_UPWARD_ALWAYS`, `BLOCK_REG_PADDING`, and `ADJUST_FIELD_ALIGN`.
- Runtime/assembly hooks include `JUMP_TABLES_IN_TEXT_SECTION`, `PROFILE_HOOK`, `CRT_CALL_STATIC_FUNCTION`, `SAVE_FP_PREFIX`, `RESTORE_FP_PREFIX`, `ASM_PREFERRED_EH_DATA_FORMAT`, `TOC_SECTION_ASM_OP`, `MINIMAL_TOC_SECTION_ASM_OP`, `ASM_DECLARE_FUNCTION_SIZE`, and `ASM_OUTPUT_SPECIAL_POOL_ENTRY_P`.
- `FBSD_TARGET_CPU_CPP_BUILTINS()` publishes the 32-bit versus 64-bit PowerPC preprocessor environment, including `__powerpc64__`, `__LP64__`, and related builtin assertions.

## Control Flow
Most behavior is macro driven, but several definitions encode explicit option branches. The driver chooses 32-bit or 64-bit assembler and linker specs based on `-m32`; builtin macro emission branches on `TARGET_64BIT`; layout hooks branch on record shape, FP-double fields, and alignment mode; exception-data and TOC decisions branch on PIC mode and 64-bit status.

## Dependencies
- Depends on backend globals and helpers such as `rs6000_current_cmodel`, `rs6000_linux64_override_options`, `targetm.calls.function_arg_padding`, `rs6000_special_round_type_align`, and `rs6000_output_function_entry`.
- Uses generic FreeBSD spec variables like `FBSD_DYNAMIC_LINKER`, `FBSD_LINK_PG_NOTE`, and `%(link_os_freebsd)`.
- Relies on common GCC RTL/type predicates and macros including `RECORD_OR_UNION_TYPE_P`, `TYPE_MODE`, `GET_CODE`, `SYMBOL_REF_P`, `CONST_DOUBLE_P`, and DWARF encoding constants.
- Optionally integrates with linker capability probes such as `HAVE_LD_NO_DOT_SYMS`, `HAVE_LD_LARGE_TOC`, and `HAVE_LD_AS_NEEDED`.

## Integration Points
- The gcc driver consumes this file when selecting default CPU tuning and when expanding FreeBSD `-m32`/`-m64` assembler and linker specs.
- The RS/6000 backend uses its layout and section macros during argument passing, structure layout, TOC placement, constant-pool emission, profiling stubs, and exception metadata generation.
- Preprocessor builtin emission integrates with the front end so target headers and user code can distinguish 32-bit from 64-bit FreeBSD PowerPC.

## Risks
- The file mixes Linux64-style backend machinery into FreeBSD, so ABI or linker assumptions can drift if the shared Linux64 helper logic changes.
- Record-alignment and aggregate-padding rules are ABI-sensitive; mistakes here create silent calling-convention or layout incompatibilities.
- The conditional `DOT_SYMBOLS`, TOC-section, and EH-format logic depends on linker capabilities and ABI mode, making cross-toolchain mismatches a realistic failure mode.
- The explicit claim that 32-bit FreeBSD binaries must avoid 64-bit save/restore assumptions means kernel-compatibility regressions are possible if that constraint is weakened.

## Test/Build Signals
- Multilib and driver tests should confirm `-m32` and `-m64` pick the expected assembler format, linker emulation, and builtin macro set.
- ABI tests around small aggregates, double-first structs, and 64-bit exception tables are the strongest signals that the layout hooks still match the platform ABI.
- Assembly output should show `.toc`/`.toc1` versus `.got*` section selection and correct function-size directives, including dot-symbol handling where supported.
- Profiling, PIC, and shared-library link tests are direct signals for `PROFILE_HOOK`, `CRT_CALL_STATIC_FUNCTION`, and `ASM_PREFERRED_EH_DATA_FORMAT`.
