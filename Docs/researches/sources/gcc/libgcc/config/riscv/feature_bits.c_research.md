# Research: sources/gcc/libgcc/config/riscv/feature_bits.c

## Purpose
This file initializes hidden runtime data structures describing the host RISC-V CPU model and supported ISA extensions, primarily for function multiversioning.

## Important APIs/Data Structures
- Hidden globals:
  - `__riscv_feature_bits { unsigned length; unsigned long long features[2]; }`
  - `__riscv_cpu_model { unsigned mvendorid; unsigned long long marchid; unsigned long long mimpid; }`
- Large macro table mapping extensions to bitset positions (`*_GROUPID`, `*_BITMASK`, `SET_EXT`).
- Linux-specific `struct riscv_hwprobe` and syscall wrapper `syscall_5_args`.
- Initializers:
  - `__init_riscv_features_bits_linux()`
  - constructor `__init_riscv_feature_bits()`

## Control Flow
- On Linux, the constructor issues the `riscv_hwprobe` syscall to request vendor, arch, impl, base-behavior, and extension bitmasks.
- It copies vendor/model IDs into `__riscv_cpu_model`.
- It builds a local two-word feature bitmap, adding implied extensions for base IMA, compressed, floating, and vector capabilities before setting individually reported extensions.
- It writes the completed bitmap and length into `__riscv_feature_bits`.
- On non-Linux targets, it zero-initializes the structures instead.
- A static `__init` flag makes the constructor idempotent.

## Dependencies
- Linux-specific path depends on syscall number `258` and kernel `riscv_hwprobe` ABI details.
- Extension availability comments reference Linux kernel version growth for newer bits.
- Uses constructor priority `101`.

## Integration Points
- Runtime support for GCC function multiversioning dispatch on RISC-V.
- Exposes hidden data consumed by code that wants host CPU/extension introspection.

## Risks
- Kernel ABI drift or missing syscall support would silently leave all features unset.
- Extension implication logic must track ISA and kernel-reporting rules; stale logic can underreport or overreport capabilities.
- The static `__init` flag is not synchronized for multithreaded early initialization, though constructor execution usually serializes startup.

## Test/Build Signals
- Validation should include symbol inspection, constructor execution, and comparison of reported features against `riscv_hwprobe` on real Linux systems.
- Non-Linux builds should confirm clean zero initialization rather than partial garbage.
