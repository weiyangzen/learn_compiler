# Research: sources/cargo/src/cargo/ops/registry/owner.rs

## Purpose
This file implements `cargo owner` operations: adding owners, removing owners, and listing owners for a crate on a registry.

## Important APIs/Data Structures
- `OwnersOptions`: input bundle for crate selection, auth token, registry selection, mutation lists, and list mode.
- `modify_owners(gctx, opts)`: public entrypoint.
- `cargo_credential::Operation::Owners`: authorization context for token retrieval.

## Control Flow
- `modify_owners` determines the target crate name either from `opts.krate` or from the current workspace package discovered via root manifest search.
- It resolves source IDs and constructs an authenticated registry client with `force_update = true`.
- If `to_add` is present, it calls `registry.add_owners` and prints the returned status message.
- If `to_remove` is present, it prints a removal status message and calls `registry.remove_owners`.
- If `list` is set, it fetches owners and prints each owner’s login plus optional name/email metadata.
- The function supports combining actions in one call because add, remove, and list are independent branches.

## Dependencies
- Uses workspace discovery for implicit crate selection.
- Uses shared registry client creation from `ops::registry`.
- Uses Cargo shell/drop-print helpers for user-facing output.

## Integration Points
- Couples authorization scope to the concrete crate name through `Operation::Owners`.
- Shares registry selection and token handling rules with other registry operations.

## Risks
- Implicit crate resolution from the current workspace can target the wrong crate if the working directory is not what the user expects.
- Combined mutation modes mean partial success is possible if add succeeds and remove/list fails later.
- Output is line-oriented and not structured, so downstream scripting depends on stable formatting.

## Test/Build Signals
- Good behavior signals are add/remove status lines and formatted owner listings.
- Error contexts include crate name and registry host, which makes failure origin explicit.
