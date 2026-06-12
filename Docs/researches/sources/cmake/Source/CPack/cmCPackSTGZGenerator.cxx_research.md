# Research: sources/cmake/Source/CPack/cmCPackSTGZGenerator.cxx

## Purpose
Implements the self-extracting `.sh` + tar.gz generator by extending the archive generator with a configurable shell header and executable permission handling.

## Important APIs/Data Structures
- Constructor selects gzip compression, `paxr` archive format, and `.sh` extension via `cmCPackArchiveGenerator`.
- `InitializeInternal()` resolves the shell-header template and default `@` substitution behavior.
- `PackageFiles()` delegates archive creation to the superclass and then marks all generated packages executable.
- `GenerateHeader()` reads the configured license and shell-header template, configures substitutions, computes header line count, replaces `###CPACK_HEADER_LENGTH###`, and writes the result before calling the superclass.

## Control Flow
Initialization disables top-level directory inclusion, finds `CPack.STGZ_Header.sh.in`, and stores it in `CPACK_STGZ_HEADER_FILE`. Packaging first relies on the archive superclass to build one or more tarballs, then iterates `packageFileNames` to set execute bits. Header generation injects license text into configured template content, recomputes the script line-count marker expected by the self-extractor, and prepends the header to the archive stream.

## Dependencies
- `cmCPackArchiveGenerator` and generic CPack option/configure support.
- `cmArchiveWrite`, `cmSystemTools`, and `cmsys::ifstream`.
- Platform-specific permission bits from `<fcntl.h>` and `cm_sys_stat.h`.

## Integration Points
- Consumes `CPACK_RESOURCE_FILE_LICENSE`, `CPACK_STGZ_HEADER_FILE`, and template substitution variables provided by the wider CPack configuration.
- Depends on the archive superclass for actual tar.gz payload generation.
- Produces executable shell archives suitable for direct execution on Unix-like systems.

## Risks
- The self-extractor depends on an accurate header line count; template changes can break extraction if the count logic diverges.
- Permission-setting is platform-sensitive and occurs after archive generation, so failures there can leave valid but non-executable outputs.
- License/header content is read as raw text and injected into shell script context, which makes formatting-sensitive regressions possible.

## Test/Build Signals
Signals include successful template resolution, correct executable bits on output files, and working self-extraction at runtime. Good tests should validate multi-package component output, header-length correctness, and behavior when the license or header template is missing.
