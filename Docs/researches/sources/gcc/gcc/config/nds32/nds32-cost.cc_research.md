# Research: sources/gcc/gcc/config/nds32/nds32-cost.cc

## Purpose
Implements RTL and address cost modeling for NDS32. The file provides separate heuristics for speed-focused and size-focused optimization and exposes dispatch functions used by GCC cost hooks.

## Important APIs/data structures
- `typedef bool (*rtx_cost_func) (rtx, int, int, int, int*)`
- `struct rtx_cost_model_t { speed_prefer; size_prefer; }`
- Global cost state:
  - `rtx_cost_model`
  - `insn_size_16bit`
  - `insn_size_32bit`
- Core functions:
  - `nds32_rtx_costs_speed_prefer`
  - `nds32_rtx_costs_size_prefer`
  - `nds32_init_rtx_costs`
  - `nds32_rtx_costs_impl`
  - `nds32_address_cost_speed_prefer`
  - `nds32_address_cost_speed_fwprop`
  - `nds32_address_cost_size_prefer`
  - `nds32_address_cost_impl`

## Control flow
- Initialization is explicit: `nds32_init_rtx_costs` installs the speed/size functions into `rtx_cost_model` and sets 16-bit instruction cost to 2 bytes only when `TARGET_16_BIT` is enabled.
- `nds32_rtx_costs_impl` is a dispatcher: it selects the speed or size model according to the `speed` parameter and passes through `outer_code`/`opno`.
- The speed model uses detailed opcode-specific heuristics. It special-cases constants based on immediate constraints, accounts for combined ALU+shift forms, biases DSP-friendly boolean forms, adds penalties for slow multiply targets, and returns explicit branch/divide/call costs.
- The size model is intentionally simpler. It often returns fixed 4-byte costs, but still distinguishes compressed 16-bit forms such as `movi55`, `addi333`, or short shifts based on immediate constraints.
- Address costs are separated from general RTL costs. `nds32_address_cost_impl` selects one of three models:
  - normal speed-prefer,
  - a special fwprop speed model when `current_pass->tv_id == TV_FWPROP`,
  - size-prefer.
  These models encourage post-increment/post-modify addressing and compressed address forms where possible.

## Dependencies
- Includes GCC backend/RTL headers, `tm-constrs.h` for immediate constraint helpers, and `tree-pass.h` for current-pass inspection.
- Relies on target predicates/macros such as `TARGET_16_BIT`, `TARGET_MUL_SLOW`, `TARGET_EXT_PERF`, `NDS32_EXT_DSP_P`, and `satisfies_constraint_*`.

## Integration points
- Intended to back NDS32 target hooks for `TARGET_RTX_COSTS` and address-cost hooks.
- Its heuristics influence combine, if-conversion, fwprop, instruction selection, and code-size decisions throughout optimization.

## Risks
- Cost models encode many target assumptions in hand-tuned constants; if machine descriptions change, these heuristics can become stale quickly.
- The fwprop-specific branch in `nds32_address_cost_impl` means optimization results can vary materially by pass ordering and pass identity.
- Some costs return expressions like `COSTS_N_INSNS (1) - 2`, which rely on GCC’s cost scale being larger than the decrement.

## Test/build signals
- Code-generation tests should compare size/speed output for immediates, boolean expressions, multiplies, shifts, branches, and compressed-address forms.
- Pass-sensitive tests should verify fwprop still prefers the intended address patterns.
- Build signal: all constraint helpers used here must remain available and consistent with the current NDS32 machine description.
