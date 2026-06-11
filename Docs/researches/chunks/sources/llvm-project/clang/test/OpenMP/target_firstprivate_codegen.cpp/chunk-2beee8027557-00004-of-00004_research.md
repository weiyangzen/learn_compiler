## `sources/llvm-project/clang/test/OpenMP/target_firstprivate_codegen.cpp`

This chunk is a Clang OpenMP codegen regression test made almost entirely of `FileCheck` expectations for generated LLVM IR. It validates `firstprivate` lowering for target regions, including scalar variables, pointers, fixed arrays, VLAs, nested arrays, structs, member functions, static functions, and function templates.

Important checked symbols include host-side C++ functions `_Z3fooiPd` (`foo(int,double*)`), `_Z3bariPd` (`bar(int,double*)`), `_ZN2S12r1Ei` (`S1::r1(int)`), `_ZL7fstatici`, and `_Z9ftemplateIiET_i`. Device outlined functions use mangled OpenMP names such as `__omp_offloading_*__Z3fooiPd_l63`, `_l70`, `_l111`, `__ZL7fstatici_l142`, `__ZN2S12r1Ei_l167`, and `__Z9ftemplateIiET_i_l128`.

The test heavily checks ABI-sensitive details: pointer-size-dependent context layout (`i64` slots for 64-bit, `i32` slots for 32-bit), alignment differences, struct sizes (`STRUCT_TT` copied as 16 bytes on 64-bit but 12 bytes on 32-bit), VLA size calculations, and `llvm.memcpy` intrinsic width (`i64` vs `i32`). `SIMD-ONLY*` prefixes verify non-offloading/SIMD-only host IR paths, while `TCHECK*` prefixes verify target outlined function bodies and captured context unpacking.

Dependencies visible in the IR expectations are LLVM intrinsics `@llvm.stacksave.p0`, `@llvm.stackrestore.p0`, and `@llvm.memcpy.p0.p0.i64/i32`. The code also depends on Clang’s OpenMP target outlining ABI, C++ mangling, COMDAT emission for member/template functions, and LLVM IR textual stability.

Integration role: this file protects Clang’s OpenMP `firstprivate` code generation across host/device and 32/64-bit target configurations. It ensures captured variables are copied into private storage before target body execution, arrays/VLAs are cloned with correct byte counts, and struct/member accesses preserve expected alignment and layout.

Risks: the checks are very brittle because they assert exact IR instruction order, temporary structure, alignments, and intrinsic forms. Legitimate LLVM IR cleanup, opaque-pointer lowering changes, data-layout tweaks, or OpenMP runtime ABI changes could require broad updates. The test is especially sensitive around VLA extent multiplication, stack save/restore pairing, and context slot indexing.

Study notes: read the `TCHECK` sections as device outlined functions unpacking a linear capture context, then creating firstprivate locals. Fixed arrays use constant-size `memcpy`; VLAs compute byte counts from captured extents; scalar captures are loaded from context slots into local allocas. The `SIMD-ONLY` sections show equivalent ordinary host function bodies without OpenMP outlining.
