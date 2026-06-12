# Research: sources/gcc/gcc/config/rs6000/secureplt.h

**Purpose**

`secureplt.h` is a minimal policy header that makes secure Procedure Linkage Table behavior the default for targets that include it. It does this by supplying default command-spec fragments for the compiler and linker.

**Important APIs/Data Structures**

- `CC1_SECURE_PLT_DEFAULT_SPEC` expands to `-msecure-plt` for cc1 defaults.
- `LINK_SECURE_PLT_DEFAULT_SPEC` expands to `--secure-plt` for linker defaults.

**Control Flow**

- There is no runtime control flow in this header. Its effect is entirely declarative: later target spec assembly picks up these macros and injects the defaults into compiler and linker command lines.
- Any target that includes this file inherits secure PLT defaults unless another header or spec layer overrides them afterward.

**Dependencies**

- Depends on surrounding RS/6000 target spec machinery to consume `CC1_SECURE_PLT_DEFAULT_SPEC` and `LINK_SECURE_PLT_DEFAULT_SPEC`.
- Has no includes and no local functions; it is intentionally a leaf override file.

**Integration Points**

- Used by RS/6000 subtargets that want secure PLT enabled by default without duplicating the spec strings in each OS header.
- Couples compiler-side code-generation defaults with linker-side relocation/PLT behavior, so both phases stay aligned when the feature is enabled through this header.

**Risks**

- The header is tiny, but mismatch risk is high if only one of the two defaults is changed elsewhere; compiler and linker expectations must remain consistent.
- Because the strings are unconditional defaults, including this header on a target whose binutils or runtime environment lacks secure-PLT support would break builds broadly.

**Test/Build Signals**

- The main build signal is command-line composition: target builds that include this header should show `-msecure-plt` during compilation and `--secure-plt` during linking unless explicitly overridden.
- There is no direct functional code to test here; validation comes from successful PowerPC target builds, working PLT relocation handling, and absence of compiler/linker spec mismatches.
