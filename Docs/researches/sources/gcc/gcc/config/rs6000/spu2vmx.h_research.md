# Research: sources/gcc/gcc/config/rs6000/spu2vmx.h

**Purpose**

`spu2vmx.h` provides a C++-oriented SPU compatibility API on top of VMX. It exposes SPU-named `spu_*` intrinsics as overloaded inline functions and macros that either delegate to the lower-level `si2vmx.h` translation layer or directly use native Altivec operations. The goal is source-level portability for Cell SPU code being recompiled for non-SPU PowerPC environments.

**Important APIs/Data Structures**

- The header is only active for `__cplusplus` and `!__SPU__`, because it depends heavily on C++ overloading.
- It includes `<si2vmx.h>`, which supplies the underlying `qword`-based primitive operations.
- Representative overloaded families include `spu_add`, `spu_addx`, `spu_and`, `spu_cmpeq`, `spu_cmpabseq`, `spu_cmpabsgt`, and many more across arithmetic, compare, shift, rotate, shuffle, multiply, and floating-point categories.
- Some operations are implemented as direct macros to native vector intrinsics, for example `spu_andc` to `vec_andc` and `spu_avg` to `vec_avg`.
- Unmappable features are left as explicit placeholders such as `spu_bisled`, `spu_bisled_d`, and `spu_bisled_e`, which expand to comments/no-ops rather than emulation.

**Control Flow**

- The top-level inclusion guards first reject non-C++ use and SPU-native compilation, so this layer only exists in the host-side translation scenario it was written for.
- Most overloads are straight-line adapters: cast vector operands to `qword`, call the matching `si_*` helper, cast the result back to the corresponding vector type, and return it.
- Overload resolution in C++ is the main dispatch mechanism. For example, `spu_add` has separate variants for integer, short, float, double, and scalar-immediate forms, letting source code keep SPU-style naming while the compiler selects the right wrapper.
- Semantic fallbacks come from `si2vmx.h`. If a `spu_*` wrapper targets an operation that is only approximate, abort-driven, or a no-op in `si2vmx.h`, this header inherits that behavior unchanged.

**Dependencies**

- Directly depends on `<si2vmx.h>` for the actual implementation of most translated operations.
- Indirectly depends on `vec_types.h`, Altivec/VMX vector types, and standard library abort behavior because those are part of `si2vmx.h`'s contract.
- Requires a C++ compiler mode due to overloaded function definitions.

**Integration Points**

- Serves as the higher-level compatibility surface for ported SPU codebases that expect `spu_*` naming rather than the lower-level `si_*` primitives.
- Integrates tightly with `si2vmx.h`; the two headers effectively form a two-layer translation stack, with `spu2vmx.h` handling source API shape and `si2vmx.h` handling instruction-level emulation.
- Because many wrappers are one-line casts plus delegation, changes in `si2vmx.h` propagate directly into this public compatibility layer.

**Risks**

- C++-only design means code that includes the header from C or mixed-language environments will not see the intended APIs.
- Semantic coverage is incomplete. Placeholder macros for unmappable operations and inherited no-op/abort behaviors from `si2vmx.h` can make successful compilation look more complete than it really is.
- Overloaded scalar-immediate forms often narrow through explicit casts, so signedness and width mismatches can create subtle divergences from SPU expectations.
- The header is very broad and inline-only; changes can affect many call sites at compile time with no binary compatibility boundary.

**Test/Build Signals**

- The first build signal is simply that the header compiles in C++ mode on non-SPU PowerPC targets with the expected vector support.
- Real confidence requires compiling representative SPU-style source that uses overloaded `spu_*` APIs and validating arithmetic, comparison, shuffle, and control-path behavior against known SPU results.
- Because this layer mostly delegates, failures may appear either as overload-resolution/compile errors here or as semantic mismatches inherited from `si2vmx.h` during runtime testing.
