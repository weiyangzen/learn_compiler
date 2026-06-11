# Research: sources/binutils-gdb/zlib/zconf.h

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/zconf.h`
- Purpose: concrete zlib configuration header controlling symbol names, portability shims, types, calling conventions, and large-file support.
- Important symbols/configuration: `Z_PREFIX` remaps all public and internal symbol names; platform normalization macros (`MSDOS`, `OS2`, `WIN32`, `SYS16BIT`); type and calling-convention definitions (`Byte`, `uLong`, `z_off_t`, `ZEXPORT`, `ZEXTERN`, `FAR`); feature toggles for `Z_SOLO`, `MAX_WBITS`, `MAX_MEM_LEVEL`, `ZLIB_DLL`, `ZLIB_WINAPI`, `_LARGEFILE64_SOURCE`, `_FILE_OFFSET_BITS`.
- Dependencies/integration: included transitively by most zlib sources through `zlib.h`; controls both source compatibility and ABI details across platforms; contains MVS linker-name pragmas for long symbol mapping.
- Risks/study notes: this is one of the highest-impact configuration files in the library; small macro changes can alter symbol names, structure-visible types, DLL import/export behavior, or file-offset ABI; compare with `zconf.h.in` to distinguish generated/template intent from checked-in configuration.
