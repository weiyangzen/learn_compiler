# Research: sources/cargo/tests/testsuite/https.rs

## Purpose
This file tests Cargo's HTTPS transport behavior for git dependencies and `cargo install --git`. It covers rejection of self-signed certificates by default, successful override with a configured CA certificate, and a pair of live-network smoke tests against GitHub.

## Important APIs/data structures
The central external fixture is `cargo_test_support::containers::Container`. `Container::new("apache").launch()` starts a test Apache server that serves a git repository over HTTPS with a self-signed certificate and exposes port mappings plus a way to read `/usr/local/apache2/conf/server.crt`. Tests build package manifests with `project()` or run top-level installs with `cargo_process()`.

Platform-specific error matching is handled with a local `err_msg` string chosen by `cfg!(target_os = ...)` and backend details from `curl::Version::get()` on macOS to decide whether the CA-cert success case is meaningful.

## Control flow
`self_signed_should_fail()` launches the HTTPS container, points a git dependency at it, and asserts Cargo fails during clone with a transport-layer certificate diagnostic wrapped in Cargo's standard dependency error chain. `self_signed_with_cacert()` repeats the scenario but writes the server certificate into the project and configures `[http] cainfo = "server.crt"`, expecting `cargo fetch` to succeed.

The last two tests require public network access. `github_works()` fetches a pinned git dependency from `https://github.com/rust-lang/bitflags.git`, while `github_works_cargo_install()` checks the same transport path through `cargo install --git`.

## Dependencies
The module depends on Cargo's test prelude, `cargo_process`, `Container`, project helpers, snapshot helpers, and optionally `curl` on macOS. It also relies on external conditions: container-test infrastructure for the Apache fixture and internet reachability for the GitHub smoke tests.

## Integration points
This file exercises Cargo's git-over-HTTPS path, TLS validation policy, per-project HTTP config loading, and install/fetch command integration. The CA-cert scenario specifically verifies that Cargo plumbs `[http].cainfo` down to the underlying HTTPS client.

## Risks
The tests are environment-sensitive. Container startup, certificate behavior, and error wording vary across operating systems and curl backends. The public-network tests can fail for reasons outside Cargo, and the macOS case already contains conditional skipping for vendored curl. Snapshot text in the failure case is therefore intentionally branched by platform.

## Test/build signals
Signals are stderr snapshots showing the update/install banners and the expected success or failure chain. The self-signed failure test proves rejection by matching the certificate-related trailer, while the CA-cert and GitHub tests prove successful transport by reaching the lock/install phases without clone failure.
