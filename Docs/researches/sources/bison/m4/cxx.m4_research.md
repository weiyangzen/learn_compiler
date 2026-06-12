# Research: sources/bison/m4/cxx.m4

- Purpose: Probes whether the selected C++ compiler can compile, link, and optionally run a small STL-based executable, and exposes the result to Automake/Autoconf.
- Important APIs/data structures: `BISON_TEST_FOR_WORKING_CXX_COMPILER`, `BISON_CXX_COMPILER_POSIXLY_CORRECT`; cache variable `bison_cv_cxx_works`; substitutions `BISON_CXX_WORKS`; conditional `ENABLE_CXX`.
- Control flow: The main macro pushes `AC_LANG([C++])`, compiles a program using `<iostream>`, `<map>`, and `<string>`, manually links `conftest`, runs it when not cross-compiling, then maps the result to `yes`, `no`, or `cross`; afterward it exports both a shell command fragment and an Automake conditional.
- Dependencies: Autoconf language switching, compiler and linker flags, runtime execution of `./conftest`, and the language-agnostic POSIXLY_CORRECT helper from `c-working.m4`.
- Integration points: Enables or disables C++-specific build products and protects later rules from assuming a working host-side C++ toolchain.
- Risks: Cross compilation is treated conservatively as non-working for `ENABLE_CXX`; the probe depends on standard library headers and a functioning linker, so it can fail even when bare compilation works.
- Test/build signals: `AC_CACHE_CHECK` records the decision, `BISON_CXX_WORKS` becomes `:` or `false`, and `AM_CONDITIONAL([ENABLE_CXX], ...)` directly affects generated makefiles.
