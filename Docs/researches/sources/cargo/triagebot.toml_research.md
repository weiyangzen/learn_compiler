# Research: sources/cargo/triagebot.toml

## Purpose
This file configures Rust's shared triagebot behavior for the Cargo repository. It defines which labels can be manipulated automatically or unauthenticated, which notifications fire, how review-state labels transition, and how file-path based autolabeling maps code changes to Cargo subsystems and commands.

## Important APIs/Data Structures
- Top-level TOML tables such as `[relabel]`, `[ping.windows]`, `[assign]`, `[review-submitted]`, and `[review-requested]` configure bot modules.
- Repeated `[autolabel."<label>"]` tables are the dominant data structure; each maps one label to a list of `trigger_files`.
- `[assign.owners]` defines default assignees, and `[merge-conflicts]` defines additive/removal label logic based on current label state.
- Feature-enabling empty tables like `[transfer]`, `[note]`, `[range-diff]`, and `[review-changes-since]` switch on triagebot capabilities with default behavior.

## Control Flow
- On issue or PR events, triagebot consults the label and assignment tables to decide whether to allow relabeling, auto-add waiting labels, or assign default owners.
- Review lifecycle tables drive state transitions between `S-waiting-on-review` and `S-waiting-on-author`.
- Path-triggered autolabel rules scan changed files and add labels for architecture areas like `A-workspaces`, `A-testing-cargo-itself`, or command labels such as `Command-vendor`, `Command-verify-project`, `Command-version`, and `Command-yank`.
- The config also enables quality-of-life automation such as transfer support, issue notes, view-all-comments links, and range-diff comments after rebases.

## Dependencies
- Depends on triagebot's configuration schema as documented on the Rust Forge links referenced in comments.
- Integrates with GitHub labels, reviews, changed-file metadata, and repository assignment permissions rather than Cargo runtime code.

## Integration Points
- Connects repository structure to triage workflow: moving files or adding new command/area directories without updating this file will reduce autolabel accuracy.
- Encodes contributor workflow assumptions through assignment owners, review state labels, and conflict labeling.
- The presence of `Command-*` autolabels makes this file useful for routing changes in exactly the Cargo tests and commands covered elsewhere in this work item.

## Risks
- Path-based autolabeling can silently go stale as the tree evolves, causing misrouted reviews or missing domain labels.
- Label names are effectively API surface with repository workflows; renaming labels in GitHub without updating this file will break automation.
- Empty feature tables look trivial but are semantically meaningful; accidental removal disables bot features outright.

## Test/Build Signals
- There is no local build signal in the file itself; operational signals are observed in PR label transitions, assignment behavior, and triagebot comments.
- The dense autolabel section is the main maintenance hotspot because correctness is only indirectly visible through GitHub automation outcomes.
