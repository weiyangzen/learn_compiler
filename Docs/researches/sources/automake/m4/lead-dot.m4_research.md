# Research: sources/automake/m4/lead-dot.m4

## Purpose
`lead-dot.m4` determines whether the filesystem supports filenames beginning with a dot and substitutes the prefix Automake should use for hidden helper directories like `.deps`.

## Important APIs/Data Structures
- Public macro: `AM_SET_LEADING_DOT`.
- Substituted variable: `am__leading_dot`.
- Test directory: `.tst`.

## Control Flow
- The macro removes any stale `.tst`, tries to create it, and checks whether it exists.
- If the directory creation succeeds, `am__leading_dot=.`; otherwise it falls back to `_`.
- It removes the probe directory and substitutes the chosen prefix.

## Dependencies
- Uses external `rm`, `mkdir`, and `rmdir`.
- Called by `m4/depend.m4` and `m4/init.m4`.
- Assumes configure can write to the current build directory.

## Integration Points
- `AM_SET_DEPDIR` builds `DEPDIR` from this value, yielding `.deps` or `_deps`.
- Any generated Automake helper directory that wants a hidden-prefix convention can consume the substitution.
- It is part of Automake's filesystem-portability layer.

## Risks
- Filesystem oddities are exactly what it is probing, so the test must stay extremely simple.
- Mis-detection would cause generated makefiles to look for dependency directories under the wrong name.
- Build-directory writability is required during configure.

## Test/Build Signals
- Configure-time substitution of `am__leading_dot` is the immediate signal.
- On dot-hostile filesystems, dependency directories should appear as `_deps` rather than `.deps`.
- The macro's success is usually visible indirectly through dependency tracking behavior.
