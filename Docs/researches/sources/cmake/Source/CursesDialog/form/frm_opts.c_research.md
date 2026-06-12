# Research: sources/cmake/Source/CursesDialog/form/frm_opts.c

## Purpose
`frm_opts.c` exposes the public API for reading and mutating form option flags. It is a state mutation layer; the actual behavioral impact of those flags is implemented in `frm_driver.c`.

## Important APIs/Data Structures
- Exported APIs: `set_form_opts`, `form_opts`, `form_opts_on`, `form_opts_off`.
- Uses `Form_Options` bitmasks and the `FORM::opts` field.
- Masks options against `ALL_FORM_OPTS`.

## Control Flow
- `set_form_opts` replaces the current option set.
- `form_opts_on` ORs additional flags into the current set.
- `form_opts_off` clears selected bits.
- `form_opts` returns the currently enabled public option bits.
- All write paths normalize the form before mutation.

## Dependencies
- Includes `form.priv.h`.
- Relies on `Normalize_Form`, `ALL_FORM_OPTS`, and `RETURN`.

## Integration Points
- `frm_driver.c` reads form options such as `O_BS_OVERLOAD` and `O_NL_OVERLOAD` to decide overloaded backspace/newline behavior.
- Applications call these APIs to configure driver behavior before or during form use.

## Risks
- Each mutator does `opts &= ALL_FORM_OPTS` before checking `opts & ~ALL_FORM_OPTS`; that makes the invalid-option test ineffective because unsupported bits have already been stripped. The functions therefore silently ignore unknown bits instead of reporting `E_BAD_ARGUMENT`.
- There is no posted-state guard here, so behavior can change under an active form.

## Test/Build Signals
- Simple compile surface with no conditionals.
- The main behavioral signal is whether invalid option bits are rejected as documented; from this source alone, that check looks inconsistent with the stated contract.
