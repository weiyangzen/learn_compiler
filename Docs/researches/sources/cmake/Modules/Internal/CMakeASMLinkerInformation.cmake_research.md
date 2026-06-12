# Research: sources/cmake/Modules/Internal/CMakeASMLinkerInformation.cmake

## Purpose
This generic ASM linker-information loader resolves linker-specific and platform-specific linker settings for one assembly dialect namespace selected by `ASM_DIALECT`.

## Important APIs/Data Structures
- Uses dialect-scoped variables such as `CMAKE_ASM${ASM_DIALECT}_COMPILER_LINKER_ID`.
- Optional includes: `Linker/<id>-ASM<dialect>`, `Platform/<system>-<id>-ASM<dialect>-<processor>`, and `Platform/Linker/...`.
- Tracks include success through `_INCLUDED_FILE`.
- Final marker: `CMAKE_ASM${ASM_DIALECT}_LINKER_INFORMATION_LOADED`.

## Control Flow
The file starts with `_INCLUDED_FILE=0`, then conditionally loads a linker-specific module, a processor-specific platform module, and a platform/linker module. If no linker/platform include reports success, it falls back to a system-wide `Platform/Linker/<system>-ASM<dialect>` include. It then records the loaded flag for the active dialect.

## Dependencies
- Requires `ASM_DIALECT`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, and linker ID variables from earlier compiler/linker detection.
- Depends on optional modules in `Modules/Linker` and `Modules/Platform/Linker`.

## Integration Points
- Shared by all ASM dialect wrappers such as MASM, NASM, POASM, and AT&T ASM.
- Supplies linker flag defaults consumed later during target link rule generation.

## Risks
- Behavior is highly data-driven by file naming; missing platform files degrade silently because includes are optional.
- A wrong `ASM_DIALECT` leaks into every variable and include path computed here.

## Test/Build Signals
- The expected signal is `CMAKE_ASM<dialect>_LINKER_INFORMATION_LOADED=1`.
- Platform-specific linker behavior should change when corresponding optional modules exist; absence falls back to generic settings.
