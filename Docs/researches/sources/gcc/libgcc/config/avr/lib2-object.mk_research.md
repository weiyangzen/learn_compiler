# Research: sources/gcc/libgcc/config/avr/lib2-object.mk

## Purpose
This make fragment instantiates object-file builds for AVR-specific helpers implemented in `lib2funcs.c`. It is included repeatedly by the surrounding make logic, advancing iterator variables so each inclusion emits rules for one object/module variant.

## Important APIs/Data Structures
- Iterator variables: `iter-items`, `iter-labels`, `iter-flags`, and the per-object temporaries `o`, `$o-label`, `$o-flag`.
- Pattern rules: `$o$(objext): %$(objext): $(srcdir)/config/avr/lib2funcs.c`.
- Shared-library variant: `$(o)_s$(objext): %_s$(objext): $(srcdir)/config/avr/lib2funcs.c`.
- Compile-time selectors passed into C: `-DL_$($*-label)` and `-DL_LABEL=$($*-label)` plus the object-specific extra flag.

## Control Flow
On inclusion, the fragment pulls the first pending object name from `iter-items`, the first logical label from `iter-labels`, and the first flag from `iter-flags`, then removes each consumed item from its list. It emits one normal compile rule and, when `enable_shared=yes`, one shared-object compile rule. The actual behavior of the compiled object is selected entirely by the preprocessor macros passed on the command line.

## Dependencies
- Depends on a surrounding make context that seeds `iter-items`, `iter-labels`, and `iter-flags`.
- Depends on standard libgcc make variables such as `$(gcc_compile)`, `$(gcc_s_compile)`, `$(objext)`, `$(srcdir)`, and `$(vis_hide)`.
- Depends on `config/avr/lib2funcs.c` being structured as a multi-entry compilation unit gated by `L_*` macros.

## Integration Points
- This fragment is the bridge between declarative module lists in make and the macro-specialized functions inside `lib2funcs.c`.
- It mirrors the iterator style used by other libgcc object-generator fragments, so it fits into existing build-system inclusion patterns.
- `L_LABEL` gives the C file the fixed-point suffix/type identity that the generated helper needs.

## Risks
- The three iterator lists must stay aligned; a shifted label or flag would silently build the wrong symbol under the wrong object name.
- Because behavior is entirely macro-selected, missing or misspelled `L_*` values fail as build-time omissions rather than obvious syntax errors.
- Shared and non-shared rules must stay in sync; divergence would produce inconsistent runtime symbol coverage.

## Test/Build Signals
- The fragment itself has no tests, but successful builds should emit one object per iterator entry from the same `lib2funcs.c` source.
- `enable_shared` explicitly gates parallel shared-library outputs, showing the expected dual build mode.
- The compile lines’ `-DL_*` selectors are the key signal that downstream reports for `lib2funcs.c` must be interpreted as per-object specializations.
