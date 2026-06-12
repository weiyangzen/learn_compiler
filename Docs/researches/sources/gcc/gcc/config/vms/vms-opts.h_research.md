# Research: sources/gcc/gcc/config/vms/vms-opts.h

## Purpose
`vms-opts.h` centralizes the small OpenVMS-specific option enum used by the target and front-end support code to track requested pointer-size behavior.

## Important APIs/Data Structures
- `enum vms_pointer_size` with:
  - `VMS_POINTER_SIZE_NONE`
  - `VMS_POINTER_SIZE_32`
  - `VMS_POINTER_SIZE_64`

## Control Flow
- This header contains no executable control flow. Its enum is consumed by option-processing and pragma-handling code to decide whether pointer-size mode is unset, forced to 32-bit semantics, or forced to 64-bit semantics.

## Dependencies
- Guarded by `#ifndef VMS_OPTS_H`.
- Used by VMS target support code that interprets `flag_vms_pointer_size`.

## Integration Points
- `vms-c.cc` uses the enum to initialize and change `c_default_pointer_mode`.
- `vms.h` uses the same option state to define `POINTER_SIZE`, `PTRDIFF_TYPE`, and predefined macros like `__INITIAL_POINTER_SIZE`.
- `vms.cc` uses it when deciding which CRTL aliases to create and when marking `main` with VMS runtime flags.

## Risks
- The enum is simple, so the main risk is semantic drift: if new pointer-size modes or policy distinctions are added elsewhere but not reflected here, callers may silently collapse distinct states into these three values.

## Test/Build Signals
- Build signal: successful compilation of VMS option-handling code indicates consistent enum visibility.
- Behavioral signal: tests exercising `-mpointer-size`, pragma pointer-size save/restore, and CRTL alias selection indirectly validate correct use of this enum.
