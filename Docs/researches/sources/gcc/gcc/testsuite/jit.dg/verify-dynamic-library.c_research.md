# Research: sources/gcc/gcc/testsuite/jit.dg/verify-dynamic-library.c
## Purpose
Host-side verification helper for dynamic-library output, used by another test to confirm that a generated shared object can be loaded and invoked.

## Important APIs/Data Structures
Uses POSIX dynamic loading APIs `dlopen`, `dlsym`, `dlerror`, and `dlclose`. The expected symbol is `hello_world` inside `./output-of-test-compile-to-dynamic-library.c.so`.

## Control Flow
`main` opens the generated shared object with `RTLD_NOW | RTLD_LOCAL`, clears any stale `dlerror` state, resolves `hello_world`, checks for errors after `dlsym`, calls the resolved function with `argv[0]`, closes the handle, and exits.

## Dependencies
Depends on `dlfcn.h`, `stdio.h`, and `stdlib.h`. It does not include `libgccjit.h` because it is purely a host verifier.

## Integration Points
This file is an external integration probe between a generated dynamic library and the system dynamic loader rather than a direct libgccjit API consumer.

## Risks
Loader-path assumptions, symbol name mismatches, or DSO generation failures will surface here. Because it is decoupled from the producing test, filename and symbol naming must stay in sync.

## Test/Build Signals
Signals are successful `dlopen`, successful `dlsym`, and successful invocation of the loaded `hello_world` symbol.
