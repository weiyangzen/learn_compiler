# Research: sources/binutils-gdb/zlib/win32/zlib.def

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/win32/zlib.def`
- Purpose: Windows module-definition file listing exported symbols for the zlib DLL.
- Important symbols/configuration: export set includes core APIs, advanced stream APIs, utility and large-file APIs, checksum combiners, and several internal/compatibility entry points (`deflateInit_`, `inflateBackInit_`, `gzgetc_`, `inflateValidate`, `inflateCodesUsed`, `gzopen_w`).
- Dependencies/integration: defines the Windows shared-library ABI surface independent of headers; must stay aligned with calling-convention and DLL build settings in `zconf.h`.
- Risks/study notes: export list is broader and newer than the OS/2 `.def`; removing or renaming entries is an ABI break even if C headers still compile.
