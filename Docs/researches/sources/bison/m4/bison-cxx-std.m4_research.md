# Research: sources/bison/m4/bison-cxx-std.m4

## Purpose
This Autoconf macro suite probes support for specific C++ language standards and records the first working compiler flag. It encodes Bison's notion of what library and language features are required for each standard level from C++98 through C++2B.

## Important APIs/Data Structures
Important interfaces are the exported `BISON_CXXSTD(STD)` macro, the `_BISON_CXXSTD_*_snippet` feature probes for each standard, the `_BISON_CXXSTD_testbody` dispatcher, and the call to `BISON_CHECK_COMPILER_FLAG`. The snippets themselves are structured data: they are not arbitrary examples, but concrete feature tests such as `std::optional`, nested namespaces, `std::mismatch`, `std::shared_ptr`, and range-for support.

## Control Flow
When `BISON_CXXSTD` runs, it ensures a C++ compiler exists, pushes the C++ language context, iterates over candidate flags like `-std=c++$1` and `-std=c++$1 -stdlib=libc++`, and uses `BISON_CHECK_COMPILER_FLAG` plus the standard-specific test body to find the first combination that both links and supports the required features. On success it `AC_SUBST`s a variable such as `CXX14_CXXFLAGS`.

## Dependencies
It depends on Autoconf, on the helper macro in `bison-check-compiler-flag.m4`, and on the assumption that small generated test programs are a good proxy for actual backend requirements. The chosen feature snippets encode backend needs such as `std::vector::data()` or `std::swap` on arrays.

## Integration Points
This macro integrates with build fragments like `sources/bison/examples/c++/glr/local.mk`, which rely on variables such as `CXX14_CXXFLAGS`, and with any configure logic that gates C++ example support on a standard level. It is the feature-probe side of those build conditionals.

## Risks
The main risk is probe drift: if Bison starts requiring a newer library feature but the snippet is not updated, configure may accept a compiler that later fails in real code. Conversely, overly strict probes can disable examples on toolchains that would actually work.

## Test/Build Signals
Signals include configured substitutions such as `CXX11_CXXFLAGS` or `CXX14_CXXFLAGS` and configure log messages about accepted flags. The variety of snippet content is also a signal that the project tests real library support, not just parser syntax.
