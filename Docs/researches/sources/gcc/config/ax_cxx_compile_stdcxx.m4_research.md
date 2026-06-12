# Research: sources/gcc/config/ax_cxx_compile_stdcxx.m4

## Purpose
`ax_cxx_compile_stdcxx.m4` detects whether the configured C++ compiler supports baseline C++11, C++14, or C++17 features, and adds the necessary `-std=` flags when possible.

## Important APIs/data structures
The main macro is `AX_CXX_COMPILE_STDCXX(VERSION, [ext|noext], [mandatory|optional], [suffix])`. Supporting M4 definitions provide large feature-test bodies for standards 11, 14, and 17. Important outputs include modified `CXX`, `CXXCPP`, optional suffixed variables such as `CXX_FOR_TARGET`, and `HAVE_CXX<version><suffix>`.

## Control flow
The macro validates its arguments, switches to C++ mode, and optionally redirects checks to suffixed compiler variables. It first tests whether the compiler already supports the requested standard with no extra flags. If not, it tries GNU dialect flags like `-std=gnu++11`, then strict flags such as `-std=c++11`, `+std=c++11`, or `-h std=c++11`, depending on the requested mode. Success appends the winning switch to compiler and preprocessor commands; failure either errors out for mandatory mode or records `HAVE_CXX*=0`.

## Dependencies
It depends on Autoconf C++ compile probes and the compiler's acceptance of the embedded feature-test programs.

## Integration points
Configure scripts use it to gate modern C++ code paths and to propagate language-standard flags into generated makefiles.

## Risks
The macro checks baseline syntax/features, not full library conformance. Feature-test bodies can also become dated as new compilers deprecate old experimental spellings or accept flags with incomplete support.

## Test/build signals
Signals are configure checks for default or flagged support, appended `-std=` options in `CXX`/`CXXCPP`, and `HAVE_CXX11`, `HAVE_CXX14`, or `HAVE_CXX17` substitutions/defines.
