# Research: sources/automake/m4/make.m4

## Purpose
`make.m4` probes how the host `make` handles include directives so Automake's dependency-tracking fragments can use the correct syntax.

## Important APIs/Data Structures
- Public macro: `AM_MAKE_INCLUDE`.
- Substituted variables: `am__include` and `am__quote`.
- Temporary files: `confinc.mk`, `confmf.BSD`, `confmf.GNU`, and `confinc.out`.

## Control Flow
- The macro writes a tiny included makefile and two top-level candidates: BSD-style `.include "file"` and GNU/SysV-style `include file`.
- It iterates through the candidate styles, using `AM_RUN_LOG` to invoke `${MAKE-make}` and checking whether the included target ran by examining `confinc.out`.
- On success it sets `am__include` and `am__quote` to the correct syntax; otherwise it leaves inclusion disabled with `am__include="#"`.
- Temporary files are removed before reporting the final result.

## Dependencies
- Depends on `AM_RUN_LOG` and an external `make`.
- Used by the dependency-tracking subsystem in `m4/depend.m4`.
- Uses simple shell redirection and `cat`.

## Integration Points
- Generated makefiles consume `@am__include@` and `@am__quote@` when emitting dependency includes.
- It is a prerequisite for `_AM_DEPENDENCIES`, making correct include syntax foundational to automatic dependency handling.
- Installed in the public macro set through `m4/local.mk`.

## Risks
- Old or nonstandard `make` implementations are a known portability hazard here.
- If detection misfires, dependency fragments may be silently ignored or break parsing.
- The probe is tiny by design; expanding it carelessly could itself reduce portability.

## Test/Build Signals
- Configure output reports whether include directives are supported and in which style.
- Automatic dependency tracking working on the host make is the downstream proof that `am__include` was chosen correctly.
- Fallback to `#` signals unsupported include semantics and will affect dependency-rule generation.
