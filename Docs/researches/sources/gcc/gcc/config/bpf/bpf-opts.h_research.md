# Research: sources/gcc/gcc/config/bpf/bpf-opts.h

## Purpose
This header declares small option enums used by the BPF backend. It gives stable names to ISA-version and assembly-dialect choices that are consumed across the BPF target implementation.

## Important APIs/Data Structures
- `enum bpf_isa_version { ISA_V1, ISA_V2, ISA_V3, ISA_V4 };`
- `enum bpf_asm_dialect { ASM_NORMAL, ASM_PSEUDOC };`

## Control Flow
- There is no runtime logic in this file; it exists to share symbolic option values across parser, preprocessor, assembly-printing, and codegen code.

## Dependencies
- Included by BPF backend sources such as `bpf-c.cc`, `bpf.cc`, and generated option-handling code.
- The enum values are assumed by switch statements and feature-derivation logic elsewhere.

## Integration Points
- ISA enums drive feature detection and preprocessor macro emission.
- Assembly-dialect enums control operand printing and syntax selection in final assembly.

## Risks
- Reordering enum values would silently change option semantics because other files compare or serialize these values.
- The header is small, but it forms part of the backend ABI between generated option tables and handwritten implementation code.

## Test/Build Signals
- Build success depends on all BPF sources agreeing on these enum names.
- Option and assembly-dialect tests should indirectly validate that these symbolic values still map to the intended behaviors.
