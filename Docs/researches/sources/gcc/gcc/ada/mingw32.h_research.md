# Research: sources/gcc/gcc/ada/mingw32.h

## Purpose
`mingw32.h` centralizes MinGW/Windows compatibility glue for GNAT runtime C code, especially Unicode path conversion and a late-bound thread-description API.

## Important APIs/data structures
- Conversion macros `S2WSC`, `WS2SC`, `S2WSU`, `WS2SU`, `S2WS`, and `WS2S`.
- External state `__gnat_current_codepage` and `__gnat_current_ccs_encoding`.
- Function-pointer typedef `SetThreadDescription_t` and exported pointer `pSetThreadDescription`.
- Feature defines `GNAT_UNICODE_SUPPORT`, `_UNICODE`, and `UNICODE` enable wide-character Windows APIs by default outside RTX.

## Control flow
This header contributes no executable logic by itself. Its main behavior is macro selection: under `GNAT_UNICODE_SUPPORT` the string-conversion macros call `MultiByteToWideChar` and `WideCharToMultiByte`; otherwise they degrade to `strncpy`.

## Dependencies
- Pulls in MinGW and Windows headers: `<_mingw.h>`, optionally `<tchar.h>`, and `<windows.h>`.
- Contains a Cygwin-specific workaround that predefines intrinsic-header guards before including `windows.h` when malloc poisoning would otherwise break the build.

## Integration points
- Included by runtime files such as `mkdir.c`, `rtinit.c`, `rtfinal.c`, and SEH-related code.
- Provides the shared encoding contract used when GNAT translates filenames, argv contents, and Windows I/O modes.
- `pSetThreadDescription` is initialized in `rtinit.c` and then reused elsewhere without hard-linking against newer Windows SDK exports.

## Risks
- The non-Unicode `strncpy` fallback is only a compatibility path and does not preserve Windows Unicode semantics.
- Macro-based conversion hides return-value checking; callers must know the Windows APIs' sizing/error behavior.
- Header ordering matters because of the Windows/Cygwin intrinsic workaround.

## Test/build signals
- Build signals are successful inclusion under MinGW and Cygwin variants.
- Runtime signals include correct UTF-8 filename/argv round-tripping and optional success when `SetThreadDescription` exists on the host OS.
