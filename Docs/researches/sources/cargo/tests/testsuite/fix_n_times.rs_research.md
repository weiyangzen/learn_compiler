# Research: sources/cargo/tests/testsuite/fix_n_times.rs

## Purpose

This file is a focused regression suite for the iterative portion of `cargo fix`: applying suggestions, re-running rustc to verify the result, and deciding when to retry, roll back, or stop. Instead of relying on real compiler lints, it builds a synthetic `rustc-fix-shim` executable that emits deterministic JSON diagnostics. That isolates the control logic around repeated rustc invocations and makes edge cases like overlapping suggestions or verification failures reproducible.

## Important APIs/data structures

- `enum Step`: the central test data model. Each variant maps to a single-byte protocol value consumed by the shim:
  - `SuccessNoOutput`
  - `OneFix`
  - `TwoFixOverlapping`
  - `Warning`
  - `Error`
  - `OneFixError`
  - `TwoFixExclusive`
- `expect_fix_runs_rustc_n_times(...)`: reusable harness that:
  - builds a minimal project whose `src/lib.rs` starts as `// fix-count 0`
  - configures `cargo fix --allow-no-vcs --lib`
  - injects `RUSTC=<shim>` and `RUSTC_FIX_SHIM_SEQUENCE=<encoded steps>`
  - allows per-test `Execs` customization
  - asserts stderr, final file contents, and exact rustc invocation count.
- `rustc_for_cargo_fix() -> PathBuf`: lazily builds and caches the shim binary using `OnceLock<Mutex<Option<PathBuf>>>`, avoiding rebuilds across tests.
- Shim helpers embedded as generated Rust source:
  - `output_suggestion`
  - `output_message`
  - `output_exclusive_suggestions`
  These emit rustc-style diagnostic JSON with machine-applicable suggestions or errors.
- `cargo_test_support::{Execs, basic_manifest, paths, project, str}`: supplies the command/assertion layer and fixture creation.
- `tools::wrapped_clippy_driver()`: simulates Clippy so the suite can verify Clippy-specific help text.

## Control flow

The file has two layers of control flow.

Harness layer:

1. `expect_fix_runs_rustc_n_times` converts the `Step` slice into a byte string.
2. It resolves the shim path via `rustc_for_cargo_fix`.
3. It runs `cargo fix` with the shim as `RUSTC`.
4. After execution, it asserts:
   - resulting `src/lib.rs`
   - recorded rustc invocation count in `rustc-fix-shim-count`
   - expected stderr/status.

Shim layer:

1. If the process is a probe like `rustc -Vv`, the shim delegates directly to real `rustc`.
2. Otherwise it reads and increments `rustc-fix-shim-count`.
3. It looks up the current step from `RUSTC_FIX_SHIM_SEQUENCE`.
4. It emits a suggestion, warning, error, or overlapping/exclusive suggestions, optionally exiting nonzero.

Test layer:

- `fix_no_suggestions`, `warnings`, and `starts_with_error` cover simple terminal cases.
- `fix_one_suggestion` verifies the normal two-pass flow: collect a fix, then verify with a clean rerun.
- `fix_one_overlapping` and `fix_overlapping_max` exercise repeated retry behavior when only part of a suggestion set can be applied.
- `fix_verification_failed` proves Cargo rolls changes back when the verification pass errors.
- `fix_verification_failed_clippy` checks the same path but with Clippy-specific issue/help text.
- `broken_code_no_suggestions` and `broken_code_one_suggestion` verify `--broken-code` behavior.
- `fix_exclusive_suggestions` captures the rustfix failure mode for mutually exclusive overlapping suggestions in a single diagnostic.

## Dependencies

- Standard library synchronization and path types: `PathBuf`, `Mutex`, `OnceLock`.
- Test harness support from `crate::prelude::*` and `cargo_test_support`.
- Cargo's `Execs` abstraction for status/stdout/stderr assertions.
- Real rustc for probe passthrough and the synthetic shim binary compiled on demand.
- Optional Clippy-wrapper simulation through `tools`.

The file does not depend on the broader Cargo testsuite beyond common harness utilities; all semantic behavior is synthesized locally through the shim.

## Integration points

- `cargo fix` retry/verification loop.
- rustc JSON diagnostic format as consumed by rustfix.
- rustfix conflict handling for overlapping and exclusive edits.
- Cargo's user-facing error/help reporting, including the suggestion to rerun with `--broken-code`.
- Clippy integration, specifically the altered bug-report URL and the `cargo clippy --fix` suggestion text.

This makes the file an integration test between Cargo's fix orchestration and rustfix's edit-application semantics, not between Cargo and real compiler lints.

## Risks

- The shim handcrafts JSON diagnostics. If rustfix or Cargo changes expectations around diagnostic shape, these tests may fail even if real rustc output still works.
- `fix_overlapping_max` encodes the current retry limit behavior. Any intentional change to retry count or logging will require snapshot updates.
- The `rustc-fix-shim-count` side channel is simple but brittle if command working directories or invocation patterns change.
- The exclusive-suggestion test documents a current rustfix limitation rather than ideal behavior; if rustfix improves, the assertions must be updated.
- Because the file bypasses real compiler behavior, it cannot catch integration bugs tied to actual lint emission or parser quirks.

## Test/build signals

- Success-with-fix cases emit `[CHECKING]`, `[FIXED]`, and `[FINISHED]`, and the file content changes from `// fix-count 0` to the expected counter value.
- Warning-only cases emit raw shim text plus Cargo's warning summary without `[FIXED]`.
- Verification failures emit `[ERROR] errors present after applying fixes to crate ...`, include the original diagnostics under `[NOTE]`, and either roll back or preserve broken-code edits depending on flags.
- Retry exhaustion emits `[ERROR] error applying suggestions` and still reports the subset of fixes that were applied before exhaustion.
- Exact rustc pass count is a first-class signal: every test asserts the count file equals the provided sequence length.
