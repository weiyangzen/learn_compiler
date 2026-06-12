# Research: sources/gcc/gcc/rtlhooks-def.h

## Purpose
`rtlhooks-def.h` defines the default binding layer for GCC RTL middle-end hooks. It maps named hook slots in `struct rtl_hooks` to generic fallback implementations and provides a macro initializer used to instantiate hook tables.

## Important APIs/Data Structures
- Macro aliases `RTL_HOOKS_GEN_LOWPART`, `RTL_HOOKS_GEN_LOWPART_NO_EMIT`, `RTL_HOOKS_REG_NONZERO_REG_BITS`, `RTL_HOOKS_REG_NUM_SIGN_BIT_COPIES`, and `RTL_HOOKS_REG_TRUNCATED_TO_MODE` define the default function assigned to each hook slot.
- `RTL_HOOKS_INITIALIZER` expands to a brace initializer for `struct rtl_hooks` in the exact slot order expected by `rtl.h`.
- Declares fallback functions:
  - `gen_lowpart_general(machine_mode, rtx)`
  - `reg_nonzero_bits_general(const_rtx, scalar_int_mode, scalar_int_mode, unsigned HOST_WIDE_INT *)`
  - `reg_num_sign_bit_copies_general(const_rtx, scalar_int_mode, scalar_int_mode, unsigned int *)`
  - `reg_truncated_to_mode_general(machine_mode, const_rtx)`

## Control Flow
- The header has no runtime logic; its role is compile-time binding. Consumers expand `RTL_HOOKS_INITIALIZER` into globals and call the declared fallback functions through `rtl_hooks` or directly.

## Dependencies
- Includes `rtl.h` because `struct rtl_hooks`, `rtx`, and mode types are defined there.
- The declared default implementations are provided by `rtlhooks.cc`, while `gen_lowpart_if_possible` comes from elsewhere but is named in the initializer.

## Integration Points
- `rtlhooks.cc` uses this header to define both `general_rtl_hooks` and the mutable `rtl_hooks` global.
- Target or pass code can temporarily override `rtl_hooks` members, then restore from a `RTL_HOOKS_INITIALIZER`-backed table.
- `rtlanal.cc` consults `rtl_hooks.reg_nonzero_bits` and `rtl_hooks.reg_truncated_to_mode`, so the defaults established here feed directly into value-range reasoning.

## Risks
- The initializer order must stay synchronized with `struct rtl_hooks` in `rtl.h`; a field reorder there without matching updates here would silently misbind hooks.
- Macro indirection makes refactoring less type-safe than explicit designated initializers.
- Because `gen_lowpart_if_possible` is referenced by macro name but not declared in this header, include-order expectations still matter.

## Test/Build Signals
- Any signature drift between these declarations and `rtlhooks.cc` will cause compile-time errors.
- Runtime validation happens indirectly when generic hook users call `rtl_hooks`; incorrect slot ordering would manifest as broad backend misbehavior.
