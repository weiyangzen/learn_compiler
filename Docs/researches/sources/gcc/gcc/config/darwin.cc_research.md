# Research: sources/gcc/gcc/config/darwin.cc

## Purpose
Implements most of GCC's Darwin back-end behavior. It owns Mach-O PIC symbol handling, section initialization and selection, constructor/destructor emission, DWARF and LTO asm details, Darwin option overrides, libc capability checks, CFString materialization, and assorted Darwin-specific target hooks referenced by `darwin.h`.

## Important APIs/Data Structures
- Global target state: `darwin_running_cxx`, `generating_for_darwin_version`, `ld_uses_coal_sects`, `ld_needs_eh_markers`, `ld_init_term_start_labels`, `emit_aligned_common`, `darwin_ms_struct`, `darwin_sections[]`.
- Mach-O PIC state:
  - `enum machopic_addr_class`
  - `machopic_indirection` hash entries
  - `machopic_indirections` hash table
  - helpers such as `machopic_classify_symbol`, `machopic_indirection_name`, `machopic_indirect_data_reference`, `machopic_indirect_call_target`, `machopic_legitimize_pic_address`, `machopic_finish`.
- Constructor/destructor staging: `cdtor_record`, `ctors`, `dtors`, plus `machopic_asm_out_constructor` and `machopic_asm_out_destructor`.
- Section logic: `darwin_init_sections`, `machopic_select_section`, `machopic_select_rtx_section`, `darwin_function_section`, `darwin_unique_section`, ObjC-specific section selectors.
- File-finalization and debug support: `darwin_file_start`, `darwin_file_end`, `darwin_asm_named_section`, `darwin_asm_dwarf_section`, `darwin_asm_output_dwarf_delta`, `darwin_asm_output_dwarf_offset`.
- CFString support:
  - `cfstring_descriptor`
  - `cfstring_htab`
  - `darwin_init_cfstring_builtins`, `darwin_fold_builtin`, `darwin_build_constant_cfstring`, `darwin_cfstring_p`, `darwin_enter_string_into_cfstring_table`.

## Control Flow
- Early setup:
  - `darwin_override_options()` interprets deployment target and linker-version strings, derives ABI/runtime defaults, chooses DWARF limits, adjusts PIC/PIE behavior, and decides whether legacy symbol stubs or coalesced sections are required.
  - `darwin_init_sections()` instantiates all Darwin section objects from `darwin-sections.def`.
- During code generation:
  - `machopic_*` routines classify symbols, decide when indirection is required, synthesize stub or non-lazy-pointer names, and rewrite addresses into Darwin-legal PIC forms.
  - Section selectors route data, constants, ObjC metadata, zero-sized objects, weak/comdat objects, and functions into the correct Mach-O sections based on relocation, linkage, ABI, hot/cold/startup/exit frequency, and linker capability.
  - BSS/common emitters special-case zero-sized objects and section-anchor safety.
- During assembly finalization:
  - `darwin_file_end()` flushes deferred ctors/dtors, emits ObjC image info, serializes recorded PIC indirections, appends temporary LTO asm payloads plus section-name indexes, and finally emits `.subsections_via_symbols` when anchors are not in use.
- For front ends:
  - CFString helpers lazily intern constant literals into a hash table and create synthetic readonly global variables with the Darwin CFString layout.

## Dependencies
- Broad GCC back-end infrastructure: RTL, trees, section management, assembler output, symbol tables, LTO streaming, language hooks, sanitizer support, options, and target macros.
- Declarative data from `darwin-sections.def` and, on PPC builds, `darwin-ppc-ldouble-patch.def`.
- Contracts declared in `darwin-protos.h` and policy macros from `darwin.h`.

## Integration Points
- `darwin.h` points many target hooks directly at functions implemented here.
- `darwin-c.cc` depends on CFString and `darwin_ms_struct` functionality defined here.
- Driver-validated `darwin_macosx_version_min` and linker version strings influence several option overrides and asm choices in this file.
- Objective-C metadata generation, EH lowering, LTO asm emission, and Mach-O relocation legality all converge here.

## Risks
- This file is the main policy nexus for Darwin; small changes can shift ABI, section layout, linker compatibility, or emitted relocation forms.
- Significant behavior is gated by toolchain version strings (`darwin_target_linker`, `dsymutil_version`) and deployment target parsing, so stale thresholds can silently mis-target newer Apple tools.
- Global mutable state is used throughout compilation and then partially reset in `darwin_file_end()` for JIT reuse; state-leak bugs would be subtle.
- The Mach-O PIC subsystem is hash-table and naming heavy; incorrect symbol classification or indirection naming can produce invalid assembly rather than clean internal failures.

## Test/Build Signals
- No dedicated tests are embedded in the file.
- Strong signals include successful Darwin assembly/linking across PIC, weak/comdat, ObjC, EH, CFString, and LTO cases.
- Compare-debug stability, correct section placement, and correct behavior on old versus new Darwin linkers are especially important because the file contains explicit compatibility workarounds for those cases.
