# Research: sources/bpf-next/include/acpi/acoutput.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acoutput.h`
- Purpose: ACPICA debug/error-reporting macro layer, including component IDs, debug-level masks, trace helpers, and compile-out behavior for non-debug builds.
- Important symbols: component masks `ACPI_UTILITIES`..`ASL_PREPROCESSOR`; verbosity masks `ACPI_LV_*`; module/function tagging macros `ACPI_MODULE_NAME`, `ACPI_FUNCTION_NAME`, `ACPI_DEBUG_PARAMETERS`; reporting macros `ACPI_INFO`, `ACPI_WARNING`, `ACPI_ERROR`, `ACPI_DEBUG_PRINT`; trace-return macros like `return_ACPI_STATUS`.
- Dependencies/integration: front-end for debug APIs declared in `acpixf.h`; depends on `_COMPONENT`, `acpi_dbg_level`, `acpi_dbg_layer`, `ACPI_GET_FUNCTION_NAME`, and many debug helper functions defined elsewhere.
- Risks/study notes: return-trace macros inject actual `return` statements and can change control-flow readability; behavior differs sharply across `ACPI_DEBUG_OUTPUT`, `ACPI_NO_ERROR_MESSAGES`, `COMPILER_VA_MACRO`, and `ACPI_SIMPLE_RETURN_MACROS`; the once-only helpers use static function-local state.
