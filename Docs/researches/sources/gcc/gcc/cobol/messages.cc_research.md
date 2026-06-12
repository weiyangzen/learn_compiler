# Research: sources/gcc/gcc/cobol/messages.cc

## Purpose
`messages.cc` defines the COBOL front end's diagnostic catalog and the helper functions that translate internal diagnostic IDs into GCC diagnostic emissions. It is the policy layer for warning/error/note severity, dialect gating, option labels, and message emission at current or explicit source locations.

## Important APIs/Data Structures
- `cbl_diag_t` is the central record type, carrying a diagnostic ID, CLI option string, GCC diagnostic kind, and dialect association.
- `cbl_diagnostics` is the global `std::set<cbl_diag_t>` that enumerates all registered diagnostics, including lexical, parser, dialect, and unimplemented-feature entries.
- Dialect convenience masks `dialect_mf_gnu` and `dialect_ibm_mf_gnu` encode common unions for feature classification.
- Catalog/query/update helpers: `kind_of`, `cbl_diagnostic_kind` getter/setter overloads, `cobol_warning`, `cobol_warning_suppress`, `option_of`, and `cbl_diagnostic_option`.
- Emission APIs: `cbl_message(cbl_diag_id_t, ...)`, `cbl_message(cbl_loc_t, cbl_diag_id_t, ...)`, and `dialect_ok(...)`.
- `set_verify` static initializer validates the catalog at startup against `DiagDiagDiag` and dialect-string integrity.

## Control Flow
- The file starts by building the entire diagnostic table as static data, establishing default severities for the GCC dialect baseline and marking dialect-specific extensions as errors, warnings, notes, or ignored states.
- `set_verify` runs during static initialization and asserts the table size matches the enum count while checking that every diagnostic maps to a recognized dialect string.
- Severity updates happen through mutation-by-replacement in the `std::set`: lookup existing entry, copy it, change the `kind`, erase the old element, then insert the new one.
- `cobol_warning_suppress` performs a bulk dialect-based rewrite by constructing a modified set instead of mutating in place during iteration.
- `cbl_message` resolves current severity and optional `-W...` label, then delegates to GCC's `emit_diagnostic_valist`; the location-aware overload temporarily swaps the current GCC location to the provided parser location.
- `dialect_ok` is a higher-level policy check: if the active dialect does not allow a feature (or explicitly prohibits it), it emits a standardized diagnostic naming the required/prohibiting dialect.

## Dependencies
- GCC diagnostic/location infrastructure: `diagnostic.h`, `backtrace.h`, `opts.h`, `intl.h`, `version.h`, `demangle.h`, and `emit_diagnostic_valist`.
- COBOL front-end infrastructure: `cbldiag.h`, `cdfval.h`, `lexio.h`, `symbols.h`, `inspect.h`, `genapi.h`, `genutil.h`, and `util.h`.
- Runtime/common headers from `libgcobol`, mainly for shared enums/constants such as exception and charset-related definitions.
- Global parser state: `yychar`, `yylloc`, and location getters/setters.

## Integration Points
- All front-end subsystems can report diagnostics through these helpers rather than binding directly to GCC diagnostic APIs.
- The warning option strings here must match CLI forwarding in `lang-specs.h` and option definitions elsewhere so user-facing `-W...` controls behave consistently.
- Dialect checks bridge semantic analysis and user policy, allowing parser/generator code to ask “is this construct legal under the current dialect?” without owning message formatting.

## Risks
- The diagnostic registry is a mutable global set keyed by ID. Any duplicate ID, missing enum update, or bad replacement logic can produce silent policy drift or startup assertions.
- Static initialization does real validation work; if dependencies are not ready or counts diverge, failures happen before normal compilation flow.
- Severity mutation through erase/insert works but is heavier and more error-prone than a map-like structure, especially if future ordering/comparison logic changes.
- The file couples user-visible option spellings, dialect semantics, and internal IDs in one table; inconsistencies here can affect both diagnostics and driver-facing controls.

## Test/Build Signals
- `gcc_assert(cbl_diagnostics.size() == DiagDiagDiag)` is a strong signal that enum/table synchronization is a required maintenance check.
- Regression tests should cover warning suppression, warning-as-error promotion, dialect enabling/suppression, option-string rendering, and explicit-location versus current-token emissions.
- Because the code relies on GCC location state, tests should verify diagnostics from both parser-lookahead context and manually supplied locations.
- Startup validation means build/test failures can surface immediately when adding a new diagnostic without updating the catalog.
