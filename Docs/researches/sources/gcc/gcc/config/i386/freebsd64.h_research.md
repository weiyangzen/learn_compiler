# Research: sources/gcc/gcc/config/i386/freebsd64.h

## Purpose
This header specializes the FreeBSD x86-64 target configuration, mainly refining driver specs and multilib defaults for 64-bit-first FreeBSD builds while preserving `-m32` support.

## Important APIs/data structures
- `SUBTARGET_EXTRA_SPECS`
- `CC1_SPEC`
- `LINK_SPEC`
- `MULTILIB_DEFAULTS`

## Control flow
The file is purely declarative:
1. Supplies the `fbsd_dynamic_linker` spec binding.
2. Sets `CC1_SPEC` so the frontend picks CPU defaults and translates `-profile` to `-p`.
3. Replaces `LINK_SPEC` with an x86-64-aware variant that chooses `elf_i386_fbsd` for `-m32` and `elf_x86_64_fbsd` otherwise, then layers shared/static/dynamic-linker handling.
4. Sets multilib default selection to `m64`.

## Dependencies
- Depends on FreeBSD spec macros such as `FBSD_DYNAMIC_LINKER` and `FBSD_LINK_PG_NOTE`.
- Depends on GCC driver spec processing and target multilib machinery.

## Integration points
- Used by the GCC driver when constructing `cc1` and linker invocations for FreeBSD AMD64 targets.
- Extends the broader i386/FreeBSD configuration rather than redefining ABI policy from scratch.

## Risks
- Incorrect emulation strings would hand the linker the wrong emulation for `-m32` or `-m64`.
- `CC1_SPEC` and `MULTILIB_DEFAULTS` need to stay aligned with how the target libraries are actually built.

## Test/build signals
- Key signals are successful multilib builds and driver tests that inspect emitted linker arguments for `-m32`, `-m64`, `-shared`, and `-static`.
