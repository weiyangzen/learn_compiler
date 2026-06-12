# Research: sources/gcc/libgcc/config/frv/frvend.c

## Purpose
This file emits the FR-V end sentinels for constructor, destructor, exception-frame, and optional rofixup sections.

## Important APIs/Data Structures
- Defines `__CTOR_END__`, `__DTOR_END__`, `__FRAME_END__`, and optionally `__ROFIXUP_END__` with inline assembly macros.

## Control Flow
- No runtime logic; all work is done through file-scope assembly directives that place zero or empty sentinels at section ends.

## Dependencies
- Includes `../libgcc/unwind-dw2-fde.h`.
- FDPIC mode controls whether `.rofixup` handling is emitted.

## Integration Points
- Companion to `frvbegin.c`, completing the section-boundary contracts needed by startup and EH registration code.

## Risks
- These sentinels are linker- and startup-protocol facing; incorrect placement or values would break ctor/dtor walks or frame registration bounds.

## Test/Build Signals
- Verified indirectly by correct constructor/destructor and unwinder behavior.
