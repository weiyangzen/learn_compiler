# Research: sources/autoconf/lib/m4sugar/m4sugar.m4

## Purpose

`m4sugar.m4` is the base macro layer for Autoconf. It normalizes GNU M4 builtins into the `m4_` namespace, then builds the higher-level primitives that later Autoconf and M4sh files rely on for quoting, branching, looping, diversion management, dependency tracking, text processing, and set-like storage.

## Important APIs/data structures

- Core wrappers and renames: `m4_define`, `m4_defn`, `m4_undefine`, `m4_copy`, `m4_rename`, `m4_rename_m4`.
- Diagnostics: `m4_location`, `m4_warning`, `m4_fatal`, `m4_assert`, `m4_warn`.
- Inclusion and branching: `m4_include`, `m4_sinclude`, `m4_if`, `m4_case`, `m4_cond`, `m4_ifval`, `m4_ifblank`.
- Macro-definition layer: `m4_defun`, `m4_defun_once`, `m4_require`, `m4_expand_once`, `m4_provide`.
- Diversion support: `m4_divert`, `m4_divert_push`, `m4_divert_pop`, `m4_divert_text`, `m4_undivert`.
- Collection helpers: list/argument traversal macros, plus set helpers such as `m4_set_add`, `m4_set_contains`, `m4_set_union`, `m4_set_dump`.
- Internal state is carried in macro namespaces rather than external files. Notable internal structures are the diversion stack (`_m4_divert_stack`), expansion stack (`m4_expansion_stack` helpers), and macro-backed set entries (`_m4_set(...)`).

## Control flow

Initialization happens in layers. The file first forces quoting to `[` and `]`, rejects non-GNU M4, and simulates `--prefix-builtins` by renaming raw builtins into `m4_*` names. It then defines progressively richer helper families in numbered sections: error handling, inclusion, branching, enhanced primitive wrappers, quoting, loops, diversion, macro-definition mechanics, dependency ordering, text/number/version processing, set handling, and finally `m4_init`.

`m4_init` is the runtime bootstrap point. It forbids unprefixed `m4_` names, adapts behavior depending on whether modern M4 version markers are available, optionally includes `m4sugar/foreach.m4` for older runtimes, rewrites the diversion stack base, and installs an end-of-run balance check that fatals on unmatched `m4_divert_push`.

## Dependencies

- Requires GNU M4 explicitly and exits early on incompatible implementations.
- Uses builtins such as `builtin`, `divert`, `undivert`, `pushdef`, `popdef`, `patsubst`, `regexp`, `trace*`, and `debugmode`.
- Pulls in `m4sugar/foreach.m4` only for older M4 behavior.
- Serves as a foundational dependency for other Autoconf macro libraries rather than depending on them.

## Integration points

- This file is the substrate for Autoconf's own macro language, so later macro files expect its `m4_*` abstractions to exist.
- `m4_defun`/`m4_require` style APIs are the mechanism later Autoconf layers use to express ordering and deferred expansion.
- Diversion and text helpers integrate with generated script assembly, warning paths, and tracing/debug flows.

## Risks

- The file is highly sensitive to quoting and expansion order; small edits can create recursive expansion failures that are hard to debug.
- Compatibility branches for old versus newer M4 mean behavior is intentionally version-dependent.
- Diversion-stack balance is critical; misuse in downstream macros triggers fatal teardown checks.
- Many features are implemented through macro-encoded state rather than ordinary variables, which raises the cost of local reasoning and refactoring.

## Test/build signals

- The earliest build signal is the explicit GNU M4 gate, which fails fast before any higher-level Autoconf logic can run.
- The file contains built-in diagnostic and tracing hooks (`m4_warning`, `m4_fatal`, diversion wrappers, expansion stack reporting) that act as debugging signals during macro expansion.
- `m4_init` performs a runtime integrity check on diversion push/pop balance, making bootstrap misuse observable during generation rather than silently corrupting output.
