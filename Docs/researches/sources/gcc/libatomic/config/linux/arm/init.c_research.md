# Research: sources/gcc/libatomic/config/linux/arm/init.c

## Purpose
Provides the Linux ARM ifunc-support initialization unit for libatomic. In this snapshot it mainly anchors the global capability variable `libat_have_strexbhd`, even though the constructor body is empty.

## Important APIs/Data Structures
- `bool libat_have_strexbhd` is the exported hidden state referenced by `config/linux/arm/host-config.h`.
- `init_cpu_revision` is a constructor function compiled only when `HAVE_IFUNC` is enabled.

## Control Flow
When `HAVE_IFUNC` is disabled, the entire file disappears. When enabled, the constructor is registered but currently executes no initialization logic, leaving `libat_have_strexbhd` at zero-initialized default state unless another object mutates it.

## Dependencies
- `libatomic_i.h` for visibility attributes and shared configuration macros.
- IFUNC-enabled build configurations that expect the symbol to exist.

## Integration Points
`config/linux/arm/host-config.h` declares `extern bool libat_have_strexbhd HIDDEN;` and uses it as `IFUNC_COND_1` for native byte/halfword/dword capability. This file supplies the storage for that variable and the nominal hook where runtime CPU probing would live.

## Risks
The empty constructor is the most obvious risk: within this subset there is no code that ever sets `libat_have_strexbhd`, so ifunc dispatch would treat the capability as absent. That may be intentional if alternates are selected by other means, but it is a clear audit point because the surrounding headers imply active runtime probing.

## Test/Build Signals
Build success with `HAVE_IFUNC` confirms the expected symbol is defined exactly once. Runtime inspection of ARM ifunc dispatch should verify whether `libat_have_strexbhd` remains zero or is patched by code outside this subset; otherwise subword native atomics may never be selected.
