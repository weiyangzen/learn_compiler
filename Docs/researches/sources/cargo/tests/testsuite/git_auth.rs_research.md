# Research: sources/cargo/tests/testsuite/git_auth.rs

## Purpose
This tests Cargo's user-facing behavior when git dependency fetches fail during authentication or transport setup. The module focuses on HTTP basic auth via `credential.helper`, TLS and SSH failure surfacing, retry/error messaging, and whether Cargo prints the original dependency URL or the rewritten transport URL after `insteadOf` rewriting.

## Important APIs/data structures
`setup_failed_auth_test()` is the central fixture. It binds a loopback `TcpListener`, parses a minimal subset of HTTP headers into a `HashSet<String>`, counts requests with `Arc<AtomicUsize>`, and returns the socket address, server thread, and connection counter. The helper also compiles a tiny credential helper binary and writes its path into `~/.gitconfig` through `git2::Config`.

Tests build synthetic packages with `cargo_test_support::project()`, then drive Cargo through the prelude harness with `p.cargo(...).with_status(...).with_stderr_data(...)`. `cargo_uses_gitoxide()` gates expectations because libgit2 and gitoxide produce different trailing diagnostics.

## Control flow
The file first builds a deterministic failed-auth server. `http_auth_offered()` uses it to verify two sequential HTTP requests: one anonymous probe and one retried request containing `Authorization: Basic ...` from the configured credential helper. It then asserts the final Cargo error includes the authentication-specific hint and that exactly two requests happened.

The transport-smoke tests follow the same pattern but with intentionally invalid endpoints. `https_something_happens()` accepts a TCP connection and emits junk so TLS negotiation fails. `ssh_something_happens()` accepts then drops a socket so the SSH layer fails. Both assert Cargo wraps low-level failures in dependency-update context and, for network-class failures, suggests `net.git-fetch-with-cli`.

`net_err_suggests_fetch_with_cli()` checks the retry loop and messaging for a DNS failure, then rewrites `.cargo/config.toml` to enable CLI fetching and verifies the suggestion disappears on the second run. `instead_of_url_printed()` adds a git `url.*.insteadOf` rewrite and verifies Cargo still reports the declared dependency URL at the top while mentioning the rewritten HTTP endpoint in the auth failure details.

## Dependencies
The module depends on Rust std networking/threading primitives, `git2::Config` for host git configuration, and Cargo's test support crate for project construction, manifest helpers, path discovery, and backend detection. It also relies on global home-directory state such as `~/.gitconfig` and Cargo's git cache directories under `home/.cargo/git`.

## Integration points
This file exercises Cargo's git-fetch path across credential lookup, backend-specific transport layers, retry logic, and error rendering. It integrates with config handling in two places: git's own config (`credential.helper`, `insteadOf`) and Cargo config (`net.retry`, `net.git-fetch-with-cli`). Because it asserts exact stderr fragments, it also acts as a contract for human-facing diagnostics emitted by Cargo's dependency resolution/update pipeline.

## Risks
The tests are intentionally platform-sensitive. TLS and SSH backends emit different error text on Windows, macOS, Unix, and depending on gitoxide vs libgit2. The assertions account for that, but this also makes the file fragile if backend wording changes. The helper mutates `~/.gitconfig`, so isolation failures could leak state between tests. The HTTP server only understands a narrow request shape, meaning protocol behavior changes could fail the test even if Cargo remains functionally correct.

## Test/build signals
Signals are almost entirely stderr snapshots plus a few state assertions. Success looks like exact update/failure banners, presence or absence of the CLI-fetch hint, and request-count assertions. The helper binary is compiled during setup, so the file also indirectly validates that test support can build auxiliary Rust executables and that Cargo reaches the expected git cache path shape during clone attempts.
