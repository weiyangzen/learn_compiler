# Research: sources/gcc/gcc/analyzer/sm-file.cc

## Purpose
`sm-file.cc` implements the analyzer checker for `FILE *` lifetime misuse. Its primary goals are to detect double `fclose`, track null-checked versus unchecked `fopen` results, and report leaked file handles. The file also registers stdio-related known functions whose side effects should be modeled or suppressed.

## Important APIs/Data Structures
- `fileptr_state_machine` derives from `state_machine` with states `unchecked`, `null`, `nonnull`, `closed`, and `stop`.
- `get_default_state` treats literal zero `FILE *` values as `m_null` instead of `start`.
- Diagnostic classes include `file_diagnostic`, `double_fclose`, and `file_leak`, each specializing wording and path-event descriptions.
- `get_file_using_fns()` and `is_file_using_fn_p()` define the recognized set of functions that require an open stream without closing it.
- Known-function models include `kf_stdio_output_fn`, `kf_ferror`, `kf_fileno`, `kf_fgets`, `kf_fread`, `kf_getc`, and `kf_getchar`.

## Control Flow
- `on_stmt` matches `fopen`, `fclose`, and stream-using calls.
- On `fopen`, a returned lhs in `start` transitions to `unchecked`, representing either an open stream or `NULL`.
- On `fclose`, arguments in `start`, `unchecked`, `null`, or `nonnull` transition to `closed`; if the argument is already `closed`, the checker emits `double_fclose` and forces `stop`.
- `on_condition` watches pointer comparisons against zero. `arg != 0` refines `unchecked -> nonnull`; `arg == 0` refines `unchecked -> null`.
- `can_purge_p` forbids purging `unchecked` and `nonnull`, preserving evidence needed for leak reporting.
- `on_leak` emits `file_leak` when tracked open-stream states fall out of scope.
- Known-function handlers mostly avoid precise stream-state modeling, but `kf_fgets` and `kf_fread` explicitly clobber destination buffers with conjured values to suppress stale uninitialized-data warnings.

## Dependencies
- Uses analyzer services from `sm.h`, `pending-diagnostic.h`, `call_details.h`, `program-state.h`, `region-model.h`, and `function-set.h`.
- Depends on GCC builtin/known-function infrastructure for stdio function registration.
- Uses `diagnostics::event_id_t` to link first-open/first-close events into emitted paths.

## Integration Points
- Registered through `make_fileptr_state_machine(logger *)` and then pulled into the global checker list by `make_checkers` in `sm.cc`.
- The known-function registration function `register_known_file_functions` integrates this file with the region-model call evaluator, even for cases that do not directly update checker state.
- Selftests validate the internal sortedness/sanity of the function-name set used for stream-consuming calls.

## Risks
- The checker identifies stream values by pointer/null patterns rather than precise `FILE *` type provenance, so similarly shaped pointers could receive partial modeling.
- `fclose(NULL)` is explicitly marked as unresolved in comments; current transitions allow `null -> closed`, which may not reflect all intended semantics.
- Stream-using calls are recognized, but misuse diagnostics for operating on unchecked or closed streams are largely still TODOs.
- `kf_fread` intentionally over-approximates by treating the target buffer as fully overwritten, which reduces false positives for uninitialized reads but can hide partial-read subtleties.

## Test/Build Signals
- Compiled only under `ENABLE_ANALYZER`.
- Contains `CHECKING_P` selftests (`analyzer_sm_file_cc_tests`) that assert the function-set table is sorted and sane.
- The known-function classes expose type-shape checks via `matches_call_types_p`, providing a guardrail against accidental misregistration.
