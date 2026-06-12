# Research: sources/gcc/gcc/config/aarch64/aarch64-sys-regs.def

## Purpose
This `.def` file is the canonical table of AArch64 system registers used by GCC and the GNU opcodes library. Its purpose is to map textual system register names to architectural encodings, behavioral flags, and required ISA features through repeated macro expansion. The file is data, not executable logic, but it is a critical source of truth for parsing, validation, and emission of system-register references.

## Important APIs/Data Structures
- The file requires the includer to define `SYSREG(name, encoding, flags, features)` before inclusion.
- Each entry provides four fields:
  - `name`: assembler-visible register name such as `"zcr_el1"` or `"ttbr0_el1"`.
  - `encoding`: built with `CPENC(...)`, capturing the architectural system-register encoding tuple.
  - `flags`: bitmask metadata such as `F_REG_READ` and `F_REG_128`.
  - `features`: feature predicates such as `AARCH64_NO_FEATURES`, `AARCH64_FEATURE(...)`, or `AARCH64_FEATURES(...)`.
- The table spans general control registers, tracing registers, AMU registers, virtualization registers, SVE-related registers, and many newer architectural extensions like `POE2`, `TLBID`, and `V9_5A`.

## Control Flow
There is no runtime control flow in the file itself. Its operational flow is macro-driven:

1. A consumer defines `SYSREG` to generate the desired output form, such as enum entries, parser tables, or lookup structures.
2. The consumer includes this file.
3. Each `SYSREG(...)` line expands into consumer-specific code or data.
4. The consumer then uses the generated structure to recognize register names, attach encodings, reject unavailable architectural features, or apply read/width restrictions.

The file’s comments explicitly state that it is shared with Binutils and should be kept synchronized by copying updates across projects. That makes synchronization itself part of the effective control process for this table.

## Dependencies
- Requires macro definitions from the includer:
  - `SYSREG`
  - `CPENC`
  - feature macros like `AARCH64_FEATURE`, `AARCH64_FEATURES`, and `AARCH64_NO_FEATURES`
  - flag macros such as `F_REG_READ` and `F_REG_128`
- Depends conceptually on external feature enums/bitsets that model architectural extensions.
- The top-of-file comment indicates cross-project dependency on Binutils as the upstream/shared source.

## Integration Points
- Feeds assembler and compiler support for AArch64 system register names.
- Provides GCC with the same register vocabulary used by GNU opcodes/Binutils, reducing drift between parsing and code generation tooling.
- Supports feature-gated acceptance of registers, for example SVE-related `zcr_el*` entries being tied to `AARCH64_FEATURE (SVE)`.
- The flags field integrates with consumers that must know whether a register is read-only or 128-bit wide.

## Risks
- The table is large and mechanically repetitive, so copy/paste mistakes in names, encodings, or feature gates are plausible and hard to spot by inspection.
- Because GCC and Binutils share this file by copy synchronization rather than a single live source, drift between projects is a real maintenance risk.
- Incorrect feature tagging could either reject valid code for a supported architecture level or accept unsupported system registers too early.
- Width and read-only flag mistakes would affect diagnostics and potentially assembler/codegen correctness for special registers like `ttbr*` and other wide registers.

## Test/Build Signals
- Successful builds of GCC and Binutils consumers are a structural signal that macro contracts still hold.
- Parser/assembler tests that name representative registers across feature groups are the main functional signal for this file.
- Feature-gating tests matter more than arithmetic tests here: examples should cover `AARCH64_NO_FEATURES`, single-feature registers, and multi-feature conditions such as `AARCH64_FEATURES (2, V8A, V8_3A)`.
- End-of-file entries like the SVE `zcr_el1` through `zcr_el3` are useful smoke tests because they validate both naming and extension gating at the tail of the generated table.
