# Research: sources/cargo/tests/testsuite/owner.rs

## Purpose
This file tests the `cargo owner` command for listing, adding, and removing crate owners, including the unstable asymmetric-token authentication path.

## Important APIs/Data Structures
- `setup(name, content)`: writes mock HTTP API responses into the test registry's filesystem-backed API tree.
- `registry::init()` and `RegistryBuilder::new().http_api().token(...)`: create registries with different authentication expectations.
- `p.cargo("owner ...")` combined with `.replace_crates_io(...)`: redirects the command to the mock registry.
- JSON fixture shape for `/owners` responses, including user `id`, `login`, and `name`.

## Control Flow
`simple_list` seeds an owners response and checks formatted stdout for each owner entry. `simple_add` and `simple_remove` hit endpoints with empty responses and assert that Cargo reports JSON parse failures after attempting the operation. The `*_with_asymmetric` variants configure a registry that validates authorization and then verify that add/remove succeed when `-Zasymmetric-token` is enabled on nightly.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::{project, str}`
- `cargo_test_support::registry::{self, api_path}`
- Standard library `fs`

## Integration Points
This file covers Cargo's crates.io-style owner-management API integration, output formatting for owner lists, request authentication, unstable token handling, and error propagation when the registry response body is malformed or absent.

## Risks
The tests rely on the mock registry API layout and current formatting of both success and failure output. Authentication behavior is split between stable and unstable paths, so changes to token handling can require coordinated updates.

## Test/Build Signals
Signals include exact stdout for owner listing, expected progress/error stderr for add/remove failures, and zero exit status for asymmetric-token success cases where the HTTP API server validates authorization.
