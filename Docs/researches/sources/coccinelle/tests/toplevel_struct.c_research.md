# Research: sources/coccinelle/tests/toplevel_struct.c

## Purpose
This file is a regression fixture for Coccinelle test coverage around toplevel struct. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: usb_storage_proc_info, f, usb_storage_proc_info2, not_usb_storage_proc_info. Types/structural names: SHT.

## Control flow
The fixture executes through a minimal code path built around usb_storage_proc_info, f, usb_storage_proc_info2, not_usb_storage_proc_info. Loop syntax is present, which lets matching rules validate iterator scopes, body attachment, or before/after insertion around repetitive control structures. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
There are no explicit local file dependencies in the source; the main dependency is the Coccinelle parser and regression harness that consumes it.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. The callable surface centered on usb_storage_proc_info, f, usb_storage_proc_info2, not_usb_storage_proc_info gives transformation rules stable anchors for matching.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations.
