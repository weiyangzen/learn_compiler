# Research: sources/gcc/gcc/analyzer/analyzer-language.cc

## Purpose
This implementation bridges frontend translation-unit state into the analyzer. Its main job is to capture a small set of named constants from the frontend at end-of-TU time so later analyzer models can use the exact user-header values instead of target-level guesses.

## Important APIs/Data Structures
- `analyzer_stashed_constants`: GTY-managed `hash_map<tree, tree>` keyed by identifiers and storing `INTEGER_CST` values.
- `maybe_stash_named_constant(logger *, const translation_unit &, const char *)`: looks up one constant name through the frontend hook and caches it.
- `stash_named_constants(logger *, const translation_unit &)`: enumerates the hard-coded names the analyzer currently cares about.
- `on_finish_translation_unit(const translation_unit &)`: public hook called by frontends.
- `get_stashed_constant_by_name(const char *)`: later lookup API for analyzer code.
- `log_stashed_constants(logger *)`: debugging helper.

## Control Flow
- `on_finish_translation_unit` first checks `flag_analyzer`; if the analyzer is disabled, it returns immediately.
- It optionally creates a `logger` from the analyzer log file, then calls `stash_named_constants`.
- `stash_named_constants` calls `maybe_stash_named_constant` for a fixed list of names used by fd/socket and file-model code such as `O_RDONLY`, `SOCK_STREAM`, and `O_CREAT`.
- If the analyzer events channel is active, the function publishes an `analyzer_events::on_tu_finished` message carrying the logger and `translation_unit`.
- Later queries use `get_stashed_constant_by_name` to recover cached constants by identifier.

## Dependencies
- Uses GCC tree infrastructure (`tree`, `get_identifier`, `INTEGER_CST`).
- Depends on `translation_unit` from `analyzer-language.h`.
- Uses analyzer logging helpers from `analyzer-logging.h`.
- Publishes to GCC channels via `context.h` and `channels.h`.
- Relies on GC support through `GTY` and `create_ggc`.

## Integration Points
- Frontends call `ana::on_finish_translation_unit` once parsing is complete.
- Analyzer models elsewhere read cached constants through `get_stashed_constant_by_name`.
- Optional event publication lets external analyzer-event listeners observe TU completion.

## Risks
- The constant list is hard-coded; missing names silently degrade model precision.
- Only integer constants are accepted, so non-integer frontend definitions are ignored.
- State is global for the compiler process, so incorrect lifetime or cross-TU assumptions would be risky if reuse semantics ever change.

## Test/Build Signals
- Entire file is compiled only under `#if ENABLE_ANALYZER`.
- `flag_analyzer` gates runtime behavior even in analyzer-enabled builds.
- Logging and event publication provide practical validation signals when tracing TU-finalization behavior.
