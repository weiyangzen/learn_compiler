# Research: sources/gcc/gcc/config/vxworks/_vxworks-versions.h

## Purpose
This wrapper provides a stable way for GCC-supplied VxWorks headers to discover `_WRS_VXWORKS_MAJOR` and `_WRS_VXWORKS_MINOR`, even when direct inclusion of the system `version.h` would otherwise be confused by GCC’s own include paths or by `_WRS_KERNEL` side effects.

## Important APIs/data structures
- Version discovery macro `_VXWORKS_VERSION_H`, selected as either `../public/version.h` or `../h/version.h`.
- Normalized fallback for `_WRS_VXWORKS_MINOR`.
- Convenience predicates `_VXWORKS_MAJOR_*`, `_VXWORKS_MINOR_*`, and `_VXWORKS_PRE(MAJOR, MINOR)`.

## Control flow
If `_WRS_VXWORKS_MAJOR` is not already defined, the header picks a system `version.h` path based on `_VSB_CONFIG_FILE`, temporarily undefines `_WRS_KERNEL`, includes the chosen header, and then restores `_WRS_KERNEL` with `#pragma push_macro/pop_macro`. It then errors out if major version information is still unavailable and defaults the minor version to zero if absent.

## Dependencies
The header depends on the system VxWorks version header layout and on compiler support for `#pragma push_macro/pop_macro`. It assumes surrounding include-path setup makes the relative `../public` or `../h` system paths resolve correctly.

## Integration points
Other GCC wrapper headers like `_yvals-wrapper.h` and `_yvals.h` use these predicates to branch between VxWorks generations and RTP/kernel modes. It is a foundational compatibility layer for the whole `config/vxworks/` wrapper set.

## Risks
This file is sensitive to include-path precedence and system header layout changes. If VxWorks moves or renames `version.h`, wrapper behavior breaks early. The temporary `_WRS_KERNEL` suppression is also subtle; if the system headers change their transitive include behavior, this workaround may no longer be sufficient.

## Test/build signals
Preprocessor tests that include the wrapper in kernel and RTP modes across VxWorks releases are the best signal. Build failures are intentionally loud through the `_WRS_VXWORKS_MAJOR undefined` error path.
