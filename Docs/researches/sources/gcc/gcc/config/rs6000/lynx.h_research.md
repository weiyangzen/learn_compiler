# Research: sources/gcc/gcc/config/rs6000/lynx.h

## Purpose
This header retargets the rs6000 SysV configuration for LynxOS. It removes Linux/SysV4-oriented defaults, replaces driver specs with LynxOS-specific ones, forces big-endian and AIX-style structure return behavior, disables TLS assumptions, and applies a few CRT-specific longcall fixes.

## Important APIs/data structures
- Rebinds `CPP_SPEC`, `CC1_SPEC`, `ASM_SPEC`, and `LINK_SPEC` to Lynx-specific command fragments.
- Replaces `TARGET_OS_CPP_BUILTINS()` with explicit PowerPC/Lynx predefines.
- Clears `RELOCATABLE_NEEDS_FIXUP`, `SUBTARGET_EXTRA_SPECS`, and overrides `HAVE_AS_TLS` to `0`.
- `CRT_BEGIN` and `CRT_END` guarded function declarations mark ctor/dtor helpers `longcall`.

## Control flow
This header is declarative, but it changes later GCC flow by:
- forcing `-maix-struct-return` in `CC1_SPEC`,
- routing preprocessing and linking through `%(cpp_os_lynx)` and `%(link_os_lynx)`,
- disabling TLS despite assembler support detection,
- avoiding writable `.fixup`/linkonce behavior inherited from SysV4.

## Dependencies
- Depends on surrounding LynxOS top-level target support, especially `cpp_os_lynx` and `link_os_lynx` spec fragments.
- Interacts with rs6000 backend defaults from `rs6000.h`, `sysv4.h`, and `rs6000.cc`.

## Integration points
- Consumed during GCC driver and backend setup for LynxOS PowerPC builds.
- Affects CRT objects through the `__do_global_dtors_aux` and `__do_global_ctors_aux` longcall declarations.
- Ensures DWARF numbering uses the standard mapping via `RS6000_USE_DWARF_NUMBERING`.

## Risks
- Overriding `HAVE_AS_TLS` to false compensates for a configure-time mismatch; if the underlying platform changes, this could become stale.
- Forcing AIX-style struct return is ABI-critical.
- Lynx-specific spec fragments must stay aligned with the OS toolchain; a stale spec here would cause broken links or incorrect preprocessing.

## Test/build signals
- Relevant signals are LynxOS target driver tests, preprocessing macro checks, TLS codegen avoidance, and ABI tests for structure returns.
- CRT link tests are important because the `longcall` workaround is meant to prevent text-size-related failures in large images.
