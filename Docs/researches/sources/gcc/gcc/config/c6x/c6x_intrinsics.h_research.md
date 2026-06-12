# Research: sources/gcc/gcc/config/c6x/c6x_intrinsics.h

## Purpose
This header is the public intrinsic shim for C6X users. It exposes C-friendly inline functions such as `_add2`, `_smpy`, and `_extr` that map directly onto GCC machine builtins for TI C6X instructions.

## Important APIs/Data Structures
The file defines vector typedefs `__uv4qi`, `__v2hi`, and `__v2si` using GCC vector extensions. It then provides inline wrappers around machine builtins such as `__builtin_c6x_abs`, `__builtin_c6x_add2`, `__builtin_c6x_smpy2`, and `__builtin_c6x_extru`. The API surface is intentionally small and instruction-oriented rather than abstract.

## Control Flow
At include time, the file first enforces a target guard with `#if !defined(__TMS320C6X__)`, so non-C6X builds fail immediately. In C++ mode it uses `extern "C"` for stable linkage. Each intrinsic wrapper is a thin inline forwarding layer; some wrappers cast plain integer arguments to vector types before calling vector-valued builtins, then cast the result back to `int` or `long long`.

## Dependencies
The header depends on `<stdint.h>` for exact-width types and on the backend registering the corresponding `__builtin_c6x_*` names. Those builtins are created and expanded in `c6x.cc`. It also depends on the target preprocessor defines emitted by `TARGET_CPU_CPP_BUILTINS()` in `c6x.h`.

## Integration Points
`config.gcc` exports this file as an `extra_header` for `tic6x` targets, making it part of the installed compiler interface. GCC documentation mentions it in `doc/extend.texi`, and `gcc.target/tic6x/builtins/*` tests include it directly. User code interfaces with the backend almost entirely through this header for instruction-specific intrinsics.

## Risks
The wrappers assume exact builtin names, argument modes, and vector-cast semantics. If builtin registration or mode lowering changes in `c6x.cc`, this header can compile but mis-lower operations. Because it uses raw casts between scalar integers and vector types, portability outside the intended target and ABI is intentionally poor. The target guard prevents misuse, but it also means cross-target headers or generic code must isolate these includes carefully.

## Test/Build Signals
There are direct tests under `gcc/testsuite/gcc.target/tic6x/builtins/` that include this header. Build wiring comes from `config.gcc`, which lists `c6x_intrinsics.h` as an extra installed header for `tic6x` targets. Breakage usually shows up either as missing builtin declarations during compiler build/install or as testsuite failures in intrinsic code generation.
