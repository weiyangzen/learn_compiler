# Research: sources/gcc/gcc/config/vax/netbsd-elf.h

## Purpose
This header configures the VAX ELF target for NetBSD by supplying OS builtins, driver specs, entry-point metadata, and a NetBSD-specific default feature set.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` delegates to `NETBSD_OS_CPP_BUILTINS_ELF()`.
- `CPP_SPEC`, `CC1_SPEC`, and `CC1PLUS_SPEC` compose NetBSD and VAX specs.
- `NETBSD_ENTRY_POINT` and `EXTRA_SPECS` provide driver-visible metadata.
- `LINK_SPEC` is delegated to `NETBSD_LINK_SPEC_ELF`.
- `TARGET_DEFAULT` becomes `MASK_QMATH`.

## Control flow
- On inclusion, the file replaces generic OS builtins with NetBSD ELF ones.
- It preserves optional NetBSD cc1 additions through `NETBSD_CC1_AND_CC1PLUS_SPEC`, then appends the VAX PIC-related cc1 specs.
- Link behavior is routed through the shared NetBSD ELF link spec instead of the older static-only fallback kept in the disabled `#if 0` block.
- The target default is switched to the GAS-oriented qmath-enabled configuration.

## Dependencies
- Depends on shared NetBSD target macros such as `NETBSD_CPP_SPEC`, `NETBSD_LINK_SPEC_ELF`, and `NETBSD_OS_CPP_BUILTINS_ELF`.
- Integrates with `vax/elf.h` through `VAX_CC1_SPEC` and `VAX_CC1PLUS_SPEC`.
- Assumes the rest of the VAX backend comes from `vax.h` and `vax.cc`.

## Integration points
- This file primarily affects driver and preprocessing behavior for the NetBSD/VAX configuration tuple.
- `TARGET_DEFAULT` influences backend code paths in `vax.cc` through the qmath option bit.
- The composed cc1 specs ensure ELF/PIC policy from `vax/elf.h` still applies under the NetBSD wrapper.

## Risks
- Spec-string composition is fragile; a small quoting or ordering mistake can silently drop PIC or NetBSD-specific options.
- The stale disabled static-link fallback is a hint that PIC/link semantics were historically delicate on this target.
- Changing `TARGET_DEFAULT` changes global code-generation assumptions for the NetBSD configuration.

## Test/build signals
- Compile-time checks mainly cover macro presence and spec concatenation.
- Effective validation should inspect produced predefines, cc1 arguments, entry-point substitution, and final NetBSD ELF link commands for VAX.
