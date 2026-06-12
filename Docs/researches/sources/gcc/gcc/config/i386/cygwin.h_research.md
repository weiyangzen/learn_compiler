# Research: sources/gcc/gcc/config/i386/cygwin.h

## Purpose
Defines the Cygwin-specific x86 target environment: predefined macros, startup/end files, library selection, C++ wrapper behavior, DLL/shared linking specs, and stack-executability policy.

## Important APIs/Data Structures
- `EXTRA_OS_CPP_BUILTINS`, `CPP_SPEC`
- `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, `LINK_SPEC`
- `CXX_WRAP_SPEC_LIST` and optional `CXX_WRAP_SPEC`
- `LIBGCC_SONAME`, `CHECK_EXECUTE_STACK_ENABLED`

## Control Flow
The file contains no runtime functions. GCC's driver and preprocessor expand the spec strings and macros to build compile and link command lines and target predefined macro sets.

## Dependencies
Depends on generic Cygwin/Windows target infrastructure, GCC spec parsing, and runtime choices like `ENABLE_SHARED_LIBGCC` and `USE_CYGWIN_LIBSTDCXX_WRAPPERS`.

## Integration Points
It sits above `cygming.h`, tailoring the shared PE/COFF target to the Cygwin runtime and library model. It also affects libstdc++ replacement wrapping and executable-stack behavior for trampolines.

## Risks
Incorrect specs here can break startup sequencing, wrong-library linkage, or shared-library naming. The executable-stack override is also security-sensitive and tied to runtime expectations.

## Test/Build Signals
Useful signals include driver tests for predefined macros and link lines, startup/end-file ordering checks, and runtime/link tests involving shared libraries, wrappers, and trampoline-related executable stack behavior.
