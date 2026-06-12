# Research: sources/cargo/crates/mdman/src/format/mod.rs

## Purpose
Defines the shared formatter trait and module split for the three output backends used by `mdman`.

## Important APIs/data structures
- Submodules: `man`, `md`, `text`.
- `Formatter` trait:
  - `render`
  - `render_options_start`
  - `render_options_end`
  - `render_option`
  - `linkify_man_to_md`

## Control flow
- This file has no runtime logic beyond trait dispatch.
- It establishes the contract that `hbs.rs` relies on for option blocks and `{{man}}` expressions, and that `lib.rs` relies on for final rendering.

## Dependencies
- `anyhow::Error` only.

## Integration points
- `mdman::convert` selects one concrete formatter implementing this trait.
- `hbs::expand` uses formatter callbacks during template expansion before markdown parsing.

## Risks
- The trait blends template-time hooks with final-render hooks, so implementers must understand both phases.
- Any trait signature change ripples through all formatter backends and helper code.

## Test/build signals
- Indirectly validated by all formatter and templating tests since all backends conform to this interface.
