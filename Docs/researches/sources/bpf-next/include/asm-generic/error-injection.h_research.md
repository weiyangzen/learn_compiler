# Research: sources/bpf-next/include/asm-generic/error-injection.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/error-injection.h`
- Purpose: infrastructure for whitelisting functions that may be fault-injected.
- Key symbols/config: `EI_ETYPE_*`, `struct error_injection_entry`, `ALLOW_ERROR_INJECTION()`, `override_function_with_return()`; active under `CONFIG_FUNCTION_ERROR_INJECTION`.
- Dependencies/integration: emits `_error_injection_whitelist` section entries consumed by fault-injection runtime.
- Risks/study notes: whitelist metadata is section-based and function-address-based, so LTO/linker transformations matter; when config is off, the API compiles to nothing/no-op.
