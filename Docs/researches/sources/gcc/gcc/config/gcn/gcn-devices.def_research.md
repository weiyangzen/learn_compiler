# Research: sources/gcc/gcc/config/gcn/gcn-devices.def

## Purpose
This file is the authoritative device catalog for the GCN target. It maps GPU names to ELF machine flags, ISA families, hsaco attribute defaults, register-file limits, generic code-object versions, architecture-family tags, and generic compatibility relationships.

## Important APIs/data structures
- One macro schema, `GCN_DEVICE(name, NAME, ELF, ISA, XNACK, SRAM_ECC, WAVE64, CU, MAX_VGPRS, GENERIC_VERSION, ARCH_FAMILY, GENERIC_NAME)`, repeated for each supported device.
- Embedded field documentation is substantive and explains the contract for each column, including which fields are external ABI/toolchain data and which are GCC-internal policy.
- Device families covered in the visible file include:
  - GFX9 / CDNA-era parts (`gfx900` through `gfx950`, plus generic aliases),
  - RDNA2 (`gfx103*`, `gfx10-3-generic`),
  - RDNA3 (`gfx110*`, `gfx115*`, `gfx11-generic`).

## Control flow
This file is declarative and intended for multi-pass inclusion:
- `gcn-opts.h` includes it to generate `PROCESSOR_*` enum values.
- Other GCC or libgomp code can redefine `GCN_DEVICE` to build lookup tables, metadata arrays, diagnostics, or option parsers.
- The documented generic-name relationships support compatibility selection between concrete devices and generic code-object targets.

## Dependencies
- Depends on surrounding code to define `GCN_DEVICE`.
- Assumes shared semantics with HSA/ROCm/LLVM/ELF definitions; the comments explicitly say some fields must match external toolchain values.
- Used by both GCC backend code and libgomp plugin logic.

## Integration points
- Feeds processor enums, ISA selection logic, code-object metadata, and generic-device compatibility.
- Serves as a shared source of truth between the compiler proper and libgomp’s GCN support.
- The feature macros in `gcn-opts.h` are defined in terms of the ISA field carried here.

## Risks
- This file is consumed by both the C preprocessor and AWK scripts, so formatting changes can break generators even if C syntax still looks valid.
- External values like ELF flags and generic-version numbers must stay aligned with LLVM assembler output and ROCm expectations.
- Adding a device requires synchronized changes in `config.gcc`, regenerated options, and potentially new tests; the comments call that out explicitly.

## Test/build signals
- Build-time signals include successful regeneration of GCN option tables and any consumers that include this file with alternate macros.
- Runtime/toolchain validation should confirm `-march=<device>` selects the expected metadata, ELF flags, and hsaco defaults.
- Libgomp offload tests on generic and concrete devices are strong integration checks.
