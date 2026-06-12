# Research: sources/cmake/Modules/Internal/CPack/CPack.STGZ_Header.sh.in

## Purpose
This shell template is the header for a self-extracting `.tar.gz` style CPack installer. It handles CLI options, optional license acceptance, destination selection, and extraction of the embedded archive payload.

## Important APIs/Data Structures
- Template variables: `@CPACK_PACKAGE_NAME@`, `@CPACK_PACKAGE_VERSION@`, `@CPACK_PACKAGE_VENDOR@`, `@CPACK_PACKAGE_FILE_NAME@`, `@CPACK_RESOURCE_FILE_LICENSE_CONTENT@`, `###CPACK_HEADER_LENGTH###`, `@CPACK_AT_SIGN@`.
- Helper shell functions: `cpack_usage`, `cpack_echo_exit`, `cpack_version`, `cpack_fix_slashes`.
- State variables: `interactive`, `cpack_skip_license`, `cpack_include_subdir`, `cpack_prefix_dir`, `toplevel`.
- Extraction tools: `pax` preferred, otherwise `tar`; `gunzip` always required.

## Control Flow
The header parses command-line options such as `--prefix`, `--include-subdir`, `--exclude-subdir`, `--skip-license`, `--help`, and `--version`. It decides whether to run interactively, optionally displays license text and prompts for acceptance, optionally asks whether to include a package subdirectory, computes the extraction target, then uses `tail` to strip off the shell header and pipe the compressed payload through `gunzip` into `pax` or `tar`. It exits with an error message if unpacking fails.

## Dependencies
- Standard POSIX shell tools plus `grep`, `sed`, `more`, `tail`, `gunzip`, and either `pax` or `tar`.
- Template substitution performed by CPack during package generation.

## Integration Points
- Forms the executable preamble of STGZ/self-extracting installers produced by CPack.
- Consumes the embedded archive appended after the header separator.

## Risks
- Tail syntax portability is handled heuristically, but shell portability remains delicate.
- Interactive prompts and license handling make automation dependent on command-line flags.
- Extraction semantics differ slightly between `pax` and `tar`, especially around symlink handling.

## Test/Build Signals
- A correct package prints version information, prompts as expected, and finishes with `Unpacking finished successfully`.
- Broken header length or missing decompression/extraction tools leads to extraction failure.
