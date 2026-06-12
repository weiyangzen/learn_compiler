# Research: sources/gcc/gcc/common/common-target.h

## Purpose
This header defines the shared data model for GCC common target hooks. It gives targets a common representation for optimization-default rules and for the `gcc_targetm_common` hook table.

## Important APIs/Data Structures
`enum opt_levels` encodes optimization-level groups such as `OPT_LEVELS_1_PLUS`, `OPT_LEVELS_2_PLUS`, `OPT_LEVELS_SIZE`, and `OPT_LEVELS_FAST`. `struct default_options` stores one optimization-default rule as `(levels, opt_index, arg, value)`. The `DEFHOOK` macros are then repurposed so including `common-target.def` declares the fields of `struct gcc_targetm_common`. The header also declares `extern struct gcc_targetm_common targetm_common;`.

## Control Flow
Runtime flow is minimal; the header mainly defines static structure. The notable compile-time flow is macro remapping: `DEFHOOKPOD`, `DEFHOOK`, and `HOOKSTRUCT` are set up so `common-target.def` becomes a concrete struct declaration.

## Dependencies
It depends on `common-target.def` as the single source of hook definitions and on the surrounding GCC option-index infrastructure because `default_options.opt_index` matches generated option codes.

## Integration Points
Target backends consume `default_options` tables to alter default optimization behavior, and all common target files instantiate `targetm_common` against the layout declared here.

## Risks
This file is an ABI-like contract inside GCC. Reordering `opt_levels`, changing `default_options` semantics, or altering macro expectations for `common-target.def` can break hook consumers widely.

## Test/Build Signals
Signals are mostly compile-time: successful struct generation from `common-target.def`, correct option-table typing, and clean linkage of the global `targetm_common`.
