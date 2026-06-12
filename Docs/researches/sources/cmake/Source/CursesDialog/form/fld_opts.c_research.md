# Research: sources/cmake/Source/CursesDialog/form/fld_opts.c

## Purpose
Implements field option mutation and retrieval for the bundled form library.

## Important APIs/Data Structures
Exports `set_field_opts`, `field_opts`, `field_opts_on`, and `field_opts_off`. All operations mask inputs against `ALL_FIELD_OPTS` and delegate actual state transitions to `_nc_Synchronize_Options(...)`.

## Control Flow
Each mutator validates the option mask, normalizes the field if needed, computes the desired final option set, and passes it to `_nc_Synchronize_Options(...)`. `field_opts(...)` returns the currently active mask filtered through `ALL_FIELD_OPTS`.

## Dependencies
Depends on `form.priv.h`, the `Field_Options` bitmask constants from `form.h`, and the internal synchronization helper. It manipulates fields’ `opts` state that many other routines inspect.

## Integration Points
The C++ widget layer uses these APIs frequently to disable autoskip, editing, activation, or static sizing on fields. This file therefore mediates much of the behavioral customization seen in `cmCursesWidget`, `cmCursesLabelWidget`, and others.

## Risks
Behavior changes are indirect because synchronization happens through a helper outside this subset. Incorrect option masking or ignored return codes can leave field state inconsistent with caller expectations.

## Test/Build Signals
Good runtime coverage includes toggling editability, visibility, and static sizing on posted and unposted fields. The C++ curses UI exercises this file extensively during widget construction.
