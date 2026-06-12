# Research: sources/gcc/gcc/common/config/epiphany/epiphany-common.cc

## Purpose
This file defines Epiphany's shared target defaults, mainly default target flags, named-section support, and one optimization-table override.

## Important APIs/Data Structures
The main data object is `epiphany_option_optimization_table`, which enables section anchors at `-O1` and above. The file also hardcodes a large default target-flag set and sets `TARGET_HAVE_NAMED_SECTIONS` to `true`.

## Control Flow
There is no executable hook logic. Behavior is expressed through preprocessor hook overrides and the optimization table.

## Dependencies
The file depends on Epiphany flag macros such as `MASK_CMOVE`, `MASK_SPLIT_LOHI`, and `MASK_POST_MODIFY`, plus GCC option metadata.

## Integration Points
These defaults are installed through `targetm_common` and influence generic option handling and section behavior for the Epiphany backend.

## Risks
The high number of hardcoded default flags means this file effectively defines the baseline Epiphany code-generation personality. Any mismatch with assembler, ABI, or later backend assumptions would have wide effect.

## Test/Build Signals
Signals are target-default option tests, named-section behavior, and successful backend builds with the chosen default flag bundle.
