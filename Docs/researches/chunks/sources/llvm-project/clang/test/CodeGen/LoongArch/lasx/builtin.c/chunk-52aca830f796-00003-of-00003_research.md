## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin.c`

This chunk is a Clang CodeGen/FileCheck test section for LoongArch LASX builtins. Each C wrapper function calls one `__builtin_lasx_*` intrinsic, and the adjacent `// CHECK-*` lines assert the emitted LLVM IR calls the corresponding `@llvm.loongarch.lasx.*` intrinsic with expected vector types, immediate operands, ABI lowering, alignment, and TBAA metadata.

Important visible symbol groups:

- Widen/extend and rotate builtins: `xvexth_*`, `xvrotri_*`, `xvextl_q_d`.
- Narrowing shift/round/saturating families: `xvsrlni_*`, `xvsrlrni_*`, `xvssrlni_*`, `xvssrlrni_*`, `xvsrani_*`, `xvsrarni_*`, `xvssrani_*`, `xvssrarni_*`.
- Branch/test-style predicates returning `int`: `xbnz_*`, `xbz_*`.
- Floating comparison mask builtins: many `xvfcmp_*_{s,d}` variants, returning integer vector masks.
- 128-bit lane conversion helpers: `cast_128*`, `concat_128*`, `extract_128_*`, `insert_128_*`.
- Immediate replication builtins: `xvrepli_{b,h,w,d}`.

The test depends on Clang’s LASX vector typedefs such as `v32i8`, `v16i16`, `v8i32`, `v4i64`, `v8f32`, `v4f64`, and their unsigned variants. It also depends on LLVM intrinsic names matching the builtin spelling convention, for example `__builtin_lasx_xvfcmp_ceq_s` lowering to `@llvm.loongarch.lasx.xvfcmp.ceq.s`.

The integration role is regression coverage for Clang’s LoongArch LASX builtin lowering and ABI behavior. The checks show 256-bit vector returns commonly lowered through `sret` pointers with `align 32`, while 128-bit vector arguments/results are sometimes ABI-coerced through `i128` and bitcast to vector types. Predicate functions return `signext i32`.

Risks and fragile points:

- The file is highly sensitive to LLVM IR spelling, attribute printing, ABI lowering details, and intrinsic names.
- Many wrappers use immediate literal `1`; this checks constant-immediate plumbing but not range boundaries.
- Signedness matters mainly through wrapper typedefs and intrinsic suffixes, while IR vector element types often collapse to the same integer widths.
- The visible chunk is partial, so typedef definitions, RUN lines, target flags, and attribute definitions like `ATTR0`, `ATTR2`, and `ATTR7` are not visible here.

Study notes: read each wrapper as a one-to-one contract: C builtin name, argument vector shape, immediate value if present, expected LLVM intrinsic, and result storage/return ABI. The 128-bit helper section is especially useful for understanding how LASX interops with narrower LSX-sized vectors through `i128` coercions and explicit bitcasts.
