# Research: sources/gcc/libgcc/config/arm/unwind-arm.h

## Purpose
This header defines ARM-specific public and semi-public unwinder helpers layered on top of the common unwind interfaces. It specializes GOT lookup, typeinfo pointer decoding, register numbering, and IP access semantics for ARM EHABI environments.

## Important APIs/data structures
- Register-number constants: `UNWIND_STACK_REG`, `UNWIND_POINTER_REG`, `FDPIC_REGNUM`.
- Weak hook: `__gnu_Unwind_Find_got`.
- Inline helper: `_Unwind_gnu_Find_got`.
- Inline pointer decoder: `_Unwind_decode_typeinfo_ptr`.
- Stub compact-model helper: `__gnu_unwind_24bit`.
- ARM-specific `_Unwind_GetIP` / `_Unwind_SetIP` macro definitions, with FreeBSD function overrides.

## Control flow
- `_Unwind_gnu_Find_got` prefers the weak runtime hook if present; otherwise it reads the FDPIC GOT register directly via inline assembly.
- `_Unwind_decode_typeinfo_ptr` loads the raw encoded value at `ptr`, returns null for zero entries, then applies target-specific relocation semantics:
- FDPIC: add GOT base and indirect through the GOT entry.
- Linux/NetBSD/FreeBSD/Fuchsia: treat the value as pcrel indirect.
- Symbian/uClinux: treat it as absolute.
- Other targets: treat it as plain pcrel.
- `__gnu_unwind_24bit` currently returns `_URC_FAILURE`, acting as a stub for unsupported compact encodings.
- On non-FreeBSD systems, `_Unwind_GetIP` and `_Unwind_SetIP` preserve the Thumb-state low bit while presenting/restoring the instruction address.

## Dependencies
- Includes `unwind-arm-common.h`.
- Depends on target macros such as `__FDPIC__`, `linux`, `__NetBSD__`, `__FreeBSD__`, `__symbian__`, `__uClinux__`, and `__fuchsia__`.
- Uses DWARF encoding constants like `DW_EH_PE_pcrel` and `DW_EH_PE_indirect` supplied by surrounding unwind headers.

## Integration points
- Consumed by ARM unwinder and language runtime code that needs target-correct LSDA/typeinfo decoding.
- Provides ABI-consistent IP handling for ARM/Thumb mixed-state programs.
- The GOT and pointer-decoding helpers matter for shared libraries, FDPIC targets, and exception type matching.

## Risks
- The header bakes in OS-specific relocation-decoding policy; incorrect macro conditions would break exception type matching at runtime.
- Thumb-state preservation in `_Unwind_SetIP` is subtle and ABI-critical.
- The 24-bit compact helper is a hard failure stub, so any future reliance on that encoding requires real implementation work.

## Test/build signals
- The conditional `_GLIBCXX_OVERRIDE_TTYPE_ENCODING` definitions are strong integration signals with libstdc++ exception metadata decoding.
- FreeBSD-specific function declarations show this header must cooperate with platform libc/unwinder expectations, not just libgcc internals.
