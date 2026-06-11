## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_codegen.cpp`

This chunk is FileCheck-based IR expectation coverage for Clang OpenMP `target teams distribute` code generation. It validates emitted device/offload entry functions and outlined team regions for several source constructs: `foo(int)` target regions at source lines 103, 113, 120, 145; `fstatic(int)` at line 200; `S1::r1(int)` at line 218; and `ftemplate<int>` at line 183.

Important symbols and ABI points:
- Offload entry symbols follow `__omp_offloading_*_<mangled-name>_l<line>` with paired `.omp_outlined` functions.
- Runtime calls checked include `__kmpc_global_thread_num`, `__kmpc_push_num_teams`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_init_4u`, and `__kmpc_for_static_fini`.
- `__kmpc_fork_teams` argument counts are explicitly checked, e.g. `i32 1`, `2`, `3`, `5`, `10`, tying captured variable lowering to the OpenMP runtime ABI.
- `CHECK3`, `CHECK9`, and `CHECK11` represent distinct expected IR shapes. Visible differences include direct formal-parameter entry points versus context-pointer unpacking, pointer alignment `4` vs `8`, and captured scalar widening through `i32` or `i64` slots.
- Loop lowering uses `.omp.lb`, `.omp.ub`, `.omp.stride`, `.omp.is_last`, `.omp.iv`, precondition blocks, static init/fini calls, and explicit upper-bound clamping.
- Both signed and unsigned loop forms are covered: `__kmpc_for_static_init_4` and `__kmpc_for_static_init_4u`, with signed `icmp sle/sgt` and unsigned `icmp ult/ugt` comparisons.
- The chunk checks preserved metadata such as `!nonnull`, `!align`, `!llvm.access.group`, and loop metadata, especially around the more complex line-145 region.

Dependencies and integration role:
- This is part of Clang’s OpenMP codegen regression suite and depends on LLVM IR textual stability plus FileCheck matching.
- It anchors Clang’s integration with the OpenMP device runtime ABI by checking exact runtime entry calls, capture packing/unpacking, alignment, and outlined function signatures.
- It also exercises ABI-sensitive lowering for small integer captures (`i8`, `i16`), arrays, VLAs, structure fields, `this` pointers, templates, and static functions.

Risks:
- The checks are highly sensitive to benign IR reshaping: temporary numbering is abstracted, but block structure, allocas, alignments, call signatures, metadata, and exact runtime constants are tightly specified.
- Small-integer capture handling is a notable risk area: several checks store `i16`/`i8` into wider cast slots and reload `i32`/`i64`, so ABI slot size or alignment changes would break expectations.
- Target data layout changes can invalidate many lines because `CHECK9` and `CHECK11` differ mainly in pointer width, context slot type, and alignment.
- The line-145 checks are broad and brittle because they combine captures, VLA dimensions, arrays, structures, loop access metadata, and dispatch-style loop control.

Study notes:
- Read the test as an ABI contract: each offload wrapper unpacks captures, optionally sets team counts, then calls `__kmpc_fork_teams`; each outlined region performs static distribute loop setup and body lowering.
- The repeated `0..9` loop shape is useful for comparing how the same OpenMP construct lowers across target modes.
- Focus on capture passing first, then loop scheduling, then body memory operations; most CHECK blocks follow that same order.
