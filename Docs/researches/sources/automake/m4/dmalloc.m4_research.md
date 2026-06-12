# Research: sources/automake/m4/dmalloc.m4

## Purpose
`dmalloc.m4` adds a configure option for enabling the dmalloc debugging allocator and wiring the necessary preprocessor and linker flags into the build.

## Important APIs/Data Structures
- Public macro: `AM_WITH_DMALLOC`.
- User option: `--with-dmalloc`.
- Side effects: `AC_DEFINE([WITH_DMALLOC], [1])`, `LIBS="$LIBS -ldmalloc"`, and `LDFLAGS="$LDFLAGS -g"`.

## Control Flow
- The macro prints a configure-time check message, parses `--with-dmalloc`, and branches on whether the option value is `yes`.
- On success it defines `WITH_DMALLOC`, appends the library and debug link flag, and prints `yes`.
- All other paths print `no` and leave the build unchanged.

## Dependencies
- Uses core Autoconf messaging and option-parsing macros.
- Assumes the presence of a linkable `-ldmalloc` if enabled.
- Has no dependencies on other Automake-specific macros in the listed subset.

## Integration Points
- Projects can call this macro from `configure.ac` to make allocator debugging opt-in.
- The resulting `WITH_DMALLOC` define and linker flags are consumed by downstream compilation and link rules.
- It is packaged with the standard Automake macro set via `m4/local.mk`.

## Risks
- It does not verify that `-ldmalloc` actually links on the host; enabling can defer failure until compile/link time.
- Appending `-g` to `LDFLAGS` is coarse and may be unexpected in some build environments.
- The macro is simple but invasive once enabled because it mutates global link flags.

## Test/Build Signals
- Configure output explicitly reports whether dmalloc was requested.
- Build verification is a successful link against `-ldmalloc` and presence of `WITH_DMALLOC` in generated config headers or compile definitions.
- Disabled mode should be a no-op beyond the printed check result.
