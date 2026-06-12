# Research: sources/cmake/Utilities/cmliblzma/common/tuklib_config.h

## Purpose
This header is the thin configuration bridge for tuklib modules. It decides whether tuklib should consume the full project-generated portability header or fall back to a minimal standard-library include set when no generated config is available.

## Important APIs/Data Structures
- `#ifdef HAVE_CONFIG_H`: switch between two include strategies.
- Configured path: include `sysdefs.h`.
- Fallback path: include `<stddef.h>`, `<stdbool.h>`, `<inttypes.h>`, and `<limits.h>`.

## Control Flow
1. If `HAVE_CONFIG_H` is defined, the header includes `sysdefs.h`, bringing in the full liblzma portability environment.
2. Otherwise it assumes a standalone utility-style build and includes only the standard headers that `tuklib_common.h` requires.

## Dependencies
- Optional dependency on generated configuration macro `HAVE_CONFIG_H`.
- Optional dependency on local `sysdefs.h`.

## Integration Points
- `tuklib_common.h` includes this file first, so all tuklib modules inherit this decision.
- The fallback path is explicitly needed by standalone utilities such as `crc32_tablegen.c`, allowing reuse outside the full configured build.

## Risks
- The fallback path assumes those standard headers are always available; it is intentionally narrower than the fully configured environment.
- If `HAVE_CONFIG_H` is set incorrectly, tuklib may compile with either too many assumptions (`sysdefs.h`) or too few (`fallback`).

## Test/Build Signals
- Two build modes matter: normal configured builds with `HAVE_CONFIG_H`, and standalone utility builds without it.
- Successful compilation of tuklib modules in both modes is the direct signal that this bridge header is doing its job.
