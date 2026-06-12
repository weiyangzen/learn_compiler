# Research: sources/gcc/gcc/config/default-jit.cc

## Purpose
Provides the default libgccjit target hook table for targets that do not need JIT-specific OS or architecture customization.

## Important APIs/Data Structures
- `struct gcc_targetjitm targetjitm = TARGETJITM_INITIALIZER;` is the only real symbol defined here.
- `#define INCLUDE_STRING` appears before `config.h`, matching configuration expectations for this translation unit.

## Control Flow
There is no runtime control flow. The file simply materializes the default JIT hook table object.

## Dependencies
- `tm_jit.h`, `jit/jit-target.h`, and `jit/jit-target-def.h`.
- Core GCC config headers for the object definition.

## Integration Points
- Linked into builds using libgccjit when no target-specific JIT hook implementation overrides `targetjitm`.
- Mirrors the pattern used by `default-c.cc`, `default-d.cc`, and `default-rust.cc`.

## Risks
- Very small surface area; the main risk is accidental addition of target-specific dependencies that would break its generic role.
- If a target expects custom JIT metadata but still uses this object, behavior stays default with no local warning.

## Test/Build Signals
- Build/link success is the main signal.
- JIT runtime behavior on targets using this default object provides the indirect behavioral check.
