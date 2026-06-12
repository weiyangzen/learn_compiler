# Research: sources/cargo/src/bin/cargo/commands/doc.rs

## Purpose
This file implements `cargo doc`. It configures documentation builds, optional browser opening, dependency inclusion, and private-item documentation before delegating to Cargo’s documentation ops.

## Important APIs/data structures
The main APIs are `cli()` and `exec`. Important structures are `UserIntent::Doc`, `DocOptions`, and `compile_opts.rustdoc_document_private_items`.

## Control flow
`exec` loads the workspace, computes a documentation intent based on `--no-deps`, builds compile options, applies the private-items toggle, constructs `DocOptions`, and calls `ops::doc`.

## Dependencies
The file depends on `cargo::ops::{self, DocOptions}` and on common compile-option helpers from the command prelude. It relies on the shared target/profile/feature parsing rather than custom argument handling.

## Integration points
It integrates with the rustdoc backend through `ops::doc`, the browser-opening/reporting path through `DocOptions`, and Cargo’s compile-option pipeline through `UserIntent::Doc`. The `deps` flag changes which units the backend documents by default.

## Risks
Documentation target selection and dependency inclusion are the main behavioral axes that can drift from user expectations. `document-private-items` also affects downstream output volume and can expose private APIs unexpectedly in generated docs.

## Test/build signals
No local tests are present. The strongest signals are compile-option construction, successful rustdoc invocation through `ops::doc`, and the explicit mapping of CLI flags to documentation intent.
