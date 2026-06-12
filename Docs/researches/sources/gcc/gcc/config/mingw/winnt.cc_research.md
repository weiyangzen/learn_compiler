# Research: sources/gcc/gcc/config/mingw/winnt.cc

## Purpose
This is the core MinGW/Windows target-support implementation file. It handles PE-specific attributes, symbol mangling, dllimport/dllexport marking, section selection, export/stub bookkeeping, late assembly directives, and x64 SEH unwind emission.

## Important APIs/Data Structures
- Attribute handlers: `ix86_handle_shared_attribute`, `mingw_handle_selectany_attribute`, `aarch64_handle_ms_abi_attribute`.
- Import/export decisions: `associated_type`, `i386_pe_determine_dllexport_p`, `i386_pe_determine_dllimport_p`, `mingw_pe_valid_dllimport_attribute_p`.
- Name mangling helpers: `gen_stdcall_or_fastcall_suffix`, `i386_pe_maybe_mangle_decl_assembler_name`, `i386_pe_mangle_decl_assembler_name`, `i386_pe_mangle_assembler_name`, `i386_pe_strip_name_encoding_full`.
- Section and relocation hooks: `mingw_pe_encode_section_info`, `mingw_pe_select_section`, `mingw_pe_unique_section`, `i386_pe_reloc_rw_mask`, `mingw_pe_section_type_flags`, `mingw_pe_asm_named_section`, `i386_pe_asm_output_aligned_decl_common`.
- Declaration/output hooks: `mingw_pe_declare_type`, `i386_pe_record_external_function`, `mingw_pe_maybe_record_exported_symbol`, `mingw_pe_record_stub`, `mingw_pe_file_end`, `mingw_pe_asm_lto_start`, `mingw_pe_asm_lto_end`.
- GC-managed lists: `extern_list`, `export_list`, `stub_list`.
- SEH machinery: `seh_frame_state` plus functions from `i386_pe_seh_init` through `i386_pe_seh_emit_except_personality`, `i386_pe_seh_init_sections`, `i386_pe_start_function`, `i386_pe_end_function`, and `i386_pe_end_cold_function`.

## Control Flow
The file participates in several backend phases. Early attribute and declaration handling decides import/export flags and naming. Section hooks run during varasm output to choose PE section names and flags. During final assembly emission, `mingw_pe_file_end()` flushes deferred external declarations, export directives, and stub sections. For x64 SEH, per-function setup starts in `i386_pe_seh_init`, tracks prologue/epilogue state through emitted frame-related patterns, and finishes with unwind metadata emission at function end.

## Dependencies
- Pulls in broad GCC backend support: trees, RTL, varasm, cgraph/LTO, exception machinery, output helpers, and target state.
- Relies on PE/COFF concepts such as `.drectve`, `.linkonce`, `.seh_*` directives, and symbol-encoding rules.
- Cooperates with Windows DLL logic implemented elsewhere, including C++ hooks and the dllimport legalization layer.

## Integration Points
- Hooks into attribute processing, assembler-name mangling, section selection, and end-of-file assembly finalization.
- Integrates with linker-facing PE features: exported-symbol directives, linkonce grouping, refptr stubs, and calling-convention decoration.
- Integrates with x64 Windows unwind support through SEH section initialization and emitted `.seh_*` directives.
- Coordinates with LTO via temporary debug-info suppression hooks.

## Risks
- This file spans many phases, so regressions can surface in parsing, codegen, assembly output, linking, or unwinding rather than at one obvious boundary.
- Deferred bookkeeping in linked lists means missing or duplicate emission bugs are possible if symbol-state predicates are wrong.
- Calling-convention mangling and import/export rules are ABI-defining behavior; even small changes can break interoperability with Windows linkers and runtimes.
- SEH state tracking is sensitive to stack layout assumptions and prologue shape, especially because the comments note explicit invariants about frame-pointer placement.

## Test/Build Signals
Important signals include Windows target bootstrap success, tests for `dllimport`/`dllexport`/`selectany`, stdcall/fastcall name decoration, section grouping, `.drectve` export emission, LTO assembly paths, and x64 SEH unwind-info correctness.
