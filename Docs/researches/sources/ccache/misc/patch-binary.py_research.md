# Research: sources/ccache/misc/patch-binary.py

## Purpose
This helper rewrites embedded default install paths inside a compiled ccache binary during binary-release installation.

## Important APIs/Data Structures
- Inputs: `sys.argv[1]` as `libexecdir`, `sys.argv[2]` as `sysconfdir`.
- Replacement table: `/usr/local/libexec` and `/usr/local/etc`, each assumed to occupy a 4096-byte NUL-padded region.
- Byte-stream I/O through `stdin` and `stdout`.

## Control Flow
The script reads the entire binary from standard input, replaces padded placeholder byte regions with padded user-selected paths, and writes the transformed binary to standard output.

## Dependencies
It depends on the compiled binary containing the exact placeholder regions and on the caller providing replacement strings short enough to fit within 4096 bytes.

## Integration Points
- Called by `misc/install.sh`.
- Coupled to install path generation in `GenerateConfigurationFile.cmake`, which embeds default path strings into the build.

## Risks
The script does blind byte replacement with no validation that replacements actually occurred or occurred exactly once. If placeholders change or multiple matching byte regions exist, the result can be wrong without explicit failure.

## Test/Build Signals
There are no self-checks. Successful installed-binary execution after `install.sh` is the effective validation.
