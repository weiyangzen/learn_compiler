# Research: sources/gcc/libbacktrace/pecoff.c

## Purpose
Implements libbacktrace support for PE/COFF executables and DLLs on Windows, combining DWARF section discovery with COFF symbol-table fallback.

## Important APIs and Data Structures
- COFF/PE layout structs such as `b_coff_file_header`, `b_coff_optional_header`, `b_coff_section_header`, and `b_coff_external_symbol`.
- Symbol support types `coff_symbol` and `coff_syminfo_data`.
- `coff_initialize_syminfo`, `coff_syminfo`, and supporting name/compare helpers build sorted lookup tables.
- `coff_add` parses one module and optionally installs DWARF-backed fileline support through `backtrace_dwarf_add`.
- Windows-only `dll_notification` and `backtrace_initialize` extend coverage to loaded modules.

## Control Flow
`coff_add` maps the DOS stub, locates the PE header, validates section and optional-header metadata, reads symbol and string tables, and scans section names for known DWARF payloads. If symbols exist, it builds an address-sorted lookup array and appends it to `state->syminfo_data`. If DWARF sections exist, it maps them in one contiguous view and hands them to `backtrace_dwarf_add`; otherwise it falls back to a no-debug callback. `backtrace_initialize` first loads the main module, then on supported Windows configurations iterates or subscribes to additional modules so later symbolization can span DLLs.

## Dependencies
Depends on libbacktrace file-view helpers, allocator/vector/sort helpers, DWARF ingestion via `backtrace_dwarf_add`, and Windows loader APIs such as `GetModuleHandle`, Toolhelp snapshots, and ntdll DLL notifications.

## Integration Points
This file is the PE/COFF object-format backend selected by configure for Windows targets. It feeds `state->syminfo_fn`, `state->syminfo_data`, and the fileline callback path used by high-level APIs like `backtrace_full` and `backtrace_print`.

## Risks
The parser handles multiple naming schemes, 32-bit versus 64-bit image bases, and DLL lifecycle updates, so offset arithmetic and loader integration are fragile. There is also a likely local bug in `dll_notification`, where `error_callback` is assigned from `dll_context->data` rather than `dll_context->error_callback`, which would mis-handle callback dispatch during dynamic module registration. When DWARF is absent, symbol-only fallback cannot produce file/line info.

## Test/Build Signals
No dedicated PE/COFF unit test appears in the listed set, so validation is indirect through broader libbacktrace behavior on Windows builds. The presence of Toolhelp and Windows header conditionals indicates multiple runtime capability tiers are supported.
