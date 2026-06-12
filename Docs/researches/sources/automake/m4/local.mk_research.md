# Research: sources/automake/m4/local.mk

## Purpose
This make fragment is the distribution/install manifest for Automake's public and internal M4 macro files, and it defines how the generated `amversion.m4` file is rebuilt.

## Important APIs/Data Structures
- `dist_automake_ac_DATA` enumerates the installable public `.m4` macro files.
- `dist_automake_internal_ac_DATA` installs internal compatibility macros such as `internal/ac-config-macro-dirs.m4`.
- Variables `system_acdir`, `automake_acdir`, and `automake_internal_acdir` define installation destinations.
- A dedicated rule regenerates `amversion.m4` from `configure.ac` and `amversion.in`.

## Control Flow
- Automake consumes the `dist_*_DATA` lists to decide which macros ship in tarballs and installs.
- The explicit `amversion.m4` rule avoids regeneration loops that would happen if `config.status` owned the file while `configure` also depended on it.
- `EXTRA_DIST += %D%/amversion.in` ensures the template source ships too.

## Dependencies
- Depends on Automake make-fragment infrastructure and variables such as `do_subst` and `generated_file_finalize`.
- References every public macro file in the `sources/automake/m4/` directory.
- Uses `rm` for regeneration cleanup.

## Integration Points
- This file is the packaging nexus for the entire M4 subset in the work item.
- It connects generated `amversion.m4` to the higher-level versioning logic in `m4/amversion.m4`.
- Installing the internal macro under a separate directory preserves Automake's public/internal distinction.

## Risks
- Omitted files here silently disappear from distribution or installation even if other code expects them.
- The custom `amversion.m4` regeneration rule exists to avoid a rebuild loop; changing that ownership model is risky.
- Destination-directory variables must stay aligned with aclocal's search expectations.

## Test/Build Signals
- Packaging signals are whether all intended `.m4` files land in Automake's macro directories.
- The regeneration rule for `amversion.m4` is a direct build signal and should produce a stable file without triggering loops.
- Install correctness is visible when aclocal/autoreconf can find the installed macros.
