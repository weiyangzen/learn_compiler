# Research: sources/gcc/gcc/config/riscv/riscv-ext-spacemit.def

## Purpose
This file adds the SpacemiT vendor extension `xsmtvdot` to the shared RISC-V extension registry. It is a minimal declarative overlay for one vector dot-product feature.

## Important APIs/Data Structures
- One `DEFINE_RISCV_EXT(...)` entry:
  - name `xsmtvdot`
  - uppercase name `XSMTVDOT`
  - dependency on `zve32x`
  - version `1.0`
  - `FLAG_GROUP` = `xsmt`
  - unallocated feature-bit metadata

## Control Flow
There is no runtime control flow. Inclusion-time macro expansion turns this one declaration into extension metadata.

## Dependencies
The file depends on the extension definition contract from `riscv-ext.def`. The only semantic dependency described in the data itself is the requirement for `zve32x`.

## Integration Points
- Makes `xsmtvdot` available for architecture strings and generated target flags.
- Supports the core description entry for `spacemit-x60` in `riscv-cores.def`, which references this extension name.

## Risks
Because the file carries a single extension used by a named core, mistakes here can invalidate that core’s default architecture string. The unallocated feature-bit fields mean feature-bit consumers cannot yet rely on a stable external mapping.

## Test/Build Signals
This file follows the same regeneration requirement as the other vendor extension inputs. Failures generally surface in generated metadata or command-line ISA parsing for the SpacemiT core/extension combination.
