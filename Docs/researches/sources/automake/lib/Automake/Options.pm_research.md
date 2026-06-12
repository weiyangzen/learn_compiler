# Research: sources/automake/lib/Automake/Options.pm

## Purpose
Tracks local and global Automake options, validates option strings, applies strictness mode, and folds warning-category switches into Automake’s diagnostic configuration.

## Important APIs/Data Structures
Exports option accessors (`option`, `global_option`, setters/unsetters), processors (`process_option_list`, `process_global_option_list`), strictness controls (`set_strictness`, `$strictness`, `$strictness_name`), and constants `FOREIGN`, `GNU`, `GNITS`. State lives in `%_options`, `%_global_options`, `_processed` flags, and saved default strictness fields.

## Control Flow
`reset` copies global options into the per-Makefile option set and restores default strictness. `_process_option_list` walks structured `{ option, where }` entries, records the defining location, handles strictness keywords, rejects removed/obsolete options, parses parameterized options like `filename-length-max=`, enforces mutual exclusion for tar formats, validates explicit version requirements via `Automake::Version::check`, and defers warning-category processing until the end so explicit warning settings override implicit strictness-derived ones.

## Dependencies
Uses `Automake::Config` for `$VERSION`, `Automake::Version` for version comparison, and `Automake::Channels`/`Automake::ChannelDefs` for warnings and errors.

## Integration Points
`Automake::Rule` imports `option` to honor `no-exeext`. Front-end parsing or configure-ac processing can feed option lists into this module to establish process-wide policy before Makefile generation. It is distributed by `sources/automake/lib/Automake/local.mk`.

## Risks
Option processing is stateful and intentionally single-shot per precedence level; calling processors twice triggers internal errors. Validation is regex-heavy and must stay synchronized with Automake’s accepted option syntax, especially version literals also recognized by `Automake::Version`.

## Test/Build Signals
The code encodes deprecation/removal paths (`dist-shar`, `dist-tarZ`, `ansi2knr`, `cygnus`, `dist-lzma`) and strictness transitions, which are strong behavioral signals for compatibility tests. Packaging through `dist_perllib_DATA` indicates this is active runtime configuration code.
