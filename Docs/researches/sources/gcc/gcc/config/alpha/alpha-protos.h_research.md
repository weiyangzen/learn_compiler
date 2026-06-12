# Research: sources/gcc/gcc/config/alpha/alpha-protos.h

## Purpose
Collects forward declarations for Alpha backend helper functions, expansion routines, address/reload logic, OpenVMS hooks, atomic splitters, and custom pass factories.

## Important APIs/Data Structures
Important declarations span many backend areas: prologue/epilogue builders, move/unaligned access expanders, builtin vector helpers, conditional-branch/setcc emitters, compare-and-swap splitters, VMS-specific ABI helpers, and pass factories `make_pass_handle_trap_shadows` and `make_pass_align_insns`.

## Control Flow
The file itself has no executable control flow. Its organization reflects Alpha backend subsystems, with conditional blocks for `REAL_VALUE_TYPE`, `RTX_CODE`, and `TARGET_ABI_OPEN_VMS`.

## Dependencies
Depends on GCC core backend types like `rtx`, `machine_mode`, `tree`, `HOST_WIDE_INT`, `rtx_insn`, `enum reg_class`, `enum memmodel`, and on OpenVMS-only types when that ABI is enabled.

## Integration Points
This header is the glue between Alpha machine descriptions, backend source files, and pass registration code. The `.md` files can reference many of these functions directly, which is why the comment calls that out explicitly.

## Risks
As a broad declaration surface, prototype drift is the main risk: machine description patterns and backend implementations must match exactly. Conditional declarations also mean configuration-specific build breakage is possible if rarely used ABI paths change.

## Test/Build Signals
Signals include clean Alpha backend compilation across ABI variants and successful machine-description references to helper functions. OpenVMS and atomic-operation tests are especially valuable because they cover conditional declaration blocks.
