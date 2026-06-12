# Research: sources/cargo/tests/testsuite/yank.rs

## Purpose
This file verifies the `cargo yank` command's argument parsing and registry interaction, including explicit versus inline version syntax, undo behavior, nightly asymmetric-token auth, and validation of malformed or incomplete crate/version inputs.

## Important APIs/Data Structures
- `setup(name, version)` creates fake API response files under the dummy registry's `api/v1/crates/<name>/<version>/` tree.
- `registry::init()` and `RegistryBuilder::new().http_api()` build registries with different API/auth characteristics.
- `replace_crates_io(registry.index_url())` redirects Cargo's registry target to the dummy server.
- `masquerade_as_nightly_cargo(&["asymmetric-token"])` enables unstable authentication behavior for the asymmetric-token test.

## Control Flow
- `explicit_version` and `inline_version` cover the two accepted ways to specify the crate version being yanked.
- The matching `--undo` paths intentionally hit EOF-parsing failures because only the `yank` response file is populated; this verifies error propagation for undo requests.
- `explicit_version_with_asymmetric` proves the HTTP API receives the correct authorization when the unstable asymmetric token mode is enabled.
- The remaining tests validate CLI parsing errors: missing `--version`, missing crate name in `@version` syntax, specifying both inline and explicit version, invalid semver text, and prefixed `v` forms.

## Dependencies
- Uses the Cargo testsuite prelude, dummy project creation, filesystem writes through `std::fs`, and registry helpers from `cargo_test_support`.
- Integrates with the `yank` command and Cargo's crates.io API client/auth code.

## Integration Points
- Protects the handoff between CLI parsing and registry API requests for yanking and unyanking published versions.
- The asymmetric-token scenario ties this file to Cargo's unstable auth plumbing and registry request header generation.

## Risks
- Registry tests are sensitive to dummy API fixture layout; changing endpoint shapes or auth requirements requires coordinated fixture updates.
- The undo failure assertions depend on the current JSON parsing path and may need updates if Cargo introduces more structured transport errors.
- Because the command accepts both positional and flag-based version syntax, parser refactors can easily break one form while leaving the other intact.

## Test/Build Signals
- Signals are command exit codes and exact stderr text for invalid inputs and failed undo requests.
- Successful cases prove real HTTP/API interaction by redirecting to a dummy index/API rather than staying purely local.
- The asymmetric-token case is especially useful as an auth regression signal because the server would reject missing authorization.
