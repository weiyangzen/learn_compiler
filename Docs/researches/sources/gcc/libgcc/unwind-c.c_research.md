# Research: sources/gcc/libgcc/unwind-c.c

## Purpose
This file implements GCC’s C personality routine, which interprets the language-specific data area (LSDA) attached to a frame and decides whether to continue unwinding or install a cleanup landing pad. It is the language-facing piece that sits on top of the generic unwinder.

## Important APIs/Data Structures
- `lsda_header_info` caches parsed LSDA header fields: function start, landing-pad base, type table base, action table pointer, and encodings.
- `parse_lsda_header` decodes the LSDA prologue.
- `PERSONALITY_FUNCTION` expands to `__gcc_personality_v0`, `__gcc_personality_sj0`, or `__gcc_personality_imp` depending on DWARF/SJLJ/SEH configuration.
- The routine uses `_Unwind_GetLanguageSpecificData`, `_Unwind_GetRegionStart`, `_Unwind_GetIP[Info]`, `_Unwind_SetGR`, and `_Unwind_SetIP`.

## Control Flow
- The personality first validates the unwind state: ARM EABI personalities delegate frame advancement through `CONTINUE_UNWINDING`, while non-ARM personalities reject unsupported versions and ignore non-cleanup phase requests.
- If LSDA is absent, unwinding continues immediately.
- `parse_lsda_header` discovers landing-pad and call-site encodings, then the function computes the active instruction pointer relative to the call-site table.
- For SJLJ mode, the “IP” is a call-site index; the routine walks the encoded table until it reaches the selected landing pad.
- For DWARF table mode, it scans call-site entries until it finds the range covering the current IP, then resolves the landing pad address.
- If a landing pad exists, the exception object is written to EH return registers and the IP is rewritten to the landing pad, returning `_URC_INSTALL_CONTEXT`.

## Dependencies
- Includes `unwind-pe.h` for encoded-pointer and LEB128 decoding.
- Depends on target macros from `auto-target.h` and EH register numbering via `__builtin_eh_return_data_regno`.
- On SEH builds, exposes `__gcc_personality_seh0` as a thin wrapper to `_GCC_specific_handler`.

## Integration Points
- Called by the core unwinder during cleanup/search handling.
- Interoperates with ARM EABI, SJLJ, and SEH variants through compile-time selection rather than separate source files.

## Risks
- The file explicitly implements only cleanup semantics for C; it does not interpret type filters or C++ catch logic.
- Incorrect LSDA encodings or malformed tables can skip cleanups or install the wrong landing pad.
- `ip_before_insn` handling is architecture-sensitive and must match the unwinder’s return-address convention.

## Test/Build Signals
- Build-time shape changes with `__ARM_EABI_UNWINDER__`, `__USING_SJLJ_EXCEPTIONS__`, `__SEH__`, and `HAVE_GETIPINFO`.
- Healthy builds should link this personality into runtimes that emit LSDA for C cleanups and verify landing-pad transfer on both DWARF and SJLJ configurations.
