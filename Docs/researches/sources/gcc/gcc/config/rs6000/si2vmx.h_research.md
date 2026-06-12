# Research: sources/gcc/gcc/config/rs6000/si2vmx.h

**Purpose**

`si2vmx.h` is a large compatibility layer that maps Cell SPU-style intrinsics onto non-SPU PowerPC/VMX facilities. It lets code written against SPU "si_*" operations compile on the PPU side by re-expressing the operations with `qword` values, Altivec/VMX intrinsics, scalar helpers, and a small number of fallback or no-op behaviors.

**Important APIs/Data Structures**

- The file is guarded by `#ifndef __SPU__`; it is only meant for non-SPU builds.
- `SPU_HALT_ACTION`, `SPU_STOP_ACTION`, and `SPU_UNSUPPORTED_ACTION` are user-overridable policy macros. By default they call `abort()`.
- Conversion helpers such as `si_from_uint`, `si_from_double`, `si_to_uint`, and `si_to_ptr` pack or unpack scalars through local unions into the `qword` representation.
- The bulk of the header is the `si_*` API family, grouped around arithmetic (`si_a`, `si_ai`, `si_dfa`, `si_mpya`), logical (`si_and`, `si_or`, `si_xor`, `si_eqv`), comparison (`si_ceq*`, `si_cgt*`, `si_fcmeq`, `si_dfcmgt`), shifts/rotates (`si_rot*`, `si_shl*`, `si_shufb`), conversions (`si_cuflt`, `si_csflt`, `si_cflts`), and miscellaneous SPU control-style operations.
- Unsupported or non-mappable operations are represented explicitly by empty/no-op macros such as `si_bisled*`, `si_dsync`, `si_sync`, `si_syncc`, `si_rdch`, `si_wrch`, and placeholder FPSCR/SPR accessors.

**Control Flow**

- Most functions are `static __inline` one-step adapters: cast inputs to `qword`, call a `vec_*` primitive or compose several such primitives, and return the result.
- Scalar packing/unpacking helpers use local unions to place values into specific lanes of a `qword`; this is straight-line logic but it encodes lane-layout assumptions.
- Some routines contain genuine control behavior rather than pure dataflow. Examples include comparison-triggered helpers like `si_heq`, `si_hgt`, and `si_hlgti`, which dispatch to the configurable halt action, and `si_stop`/`si_stopd`, which dispatch to `SPU_STOP_ACTION`.
- Several operations are only approximations or stubs. Control-style SPU channel access and synchronization primitives are defined as no-ops or zero-valued stand-ins instead of faithful emulation.

**Dependencies**

- Includes `<stdlib.h>` for the default `abort()` actions and `<vec_types.h>` for `qword` and vector typedefs.
- Relies heavily on Altivec/VMX builtin vectors and functions such as `vec_add`, `vec_and`, `vec_perm`, `vec_cmpgt`, `vec_splats`, `vec_unpackh`, `vec_sel`, and floating-point vector helpers.
- Provides the lower-level implementation substrate used by `spu2vmx.h`.

**Integration Points**

- Serves as the primitive translation layer for SPU-to-VMX porting; higher-level wrappers in `spu2vmx.h` largely forward into these `si_*` helpers.
- Integrates with user code through header inclusion only; there is no separate library object, so semantics are determined entirely at compile time.
- The override hooks for halt/stop/unsupported actions let embedding projects choose trap, logging, or test-friendly behavior before including the header.

**Risks**

- Many SPU operations are documented as "not mappable" or implemented as no-ops, so source compatibility does not imply semantic equivalence.
- Union-based scalar packing and extraction hard-code element positions such as byte index `3` or short index `1`; that is sensitive to endianness and representation expectations.
- Some helpers emulate privileged or control-path behavior with placeholders (`si_mfspr`, `si_fscrrd`, channel operations), which can hide porting bugs until runtime logic depends on true SPU semantics.
- The header is very large and inline-only, so subtle changes can affect a wide range of translated call sites without linker-visible boundaries.

**Test/Build Signals**

- The main build gate is successful compilation on non-SPU targets with VMX vector support and the expected `qword`/vector typedef environment.
- Useful coverage would come from compiling SPU-ported code and checking representative arithmetic, comparison, shuffle, and rotate results against SPU expectations; this file itself provides no dedicated tests.
- Because several operations intentionally degrade to no-ops or abort hooks, porting tests need to distinguish "builds successfully" from "semantics preserved."
