# Research: sources/gcc/gcc/config/riscv/riscv-shorten-memrefs.cc

## Purpose
This file implements an RTL optimization pass that rewrites repeated `BASE + large_offset` memory references into forms with a new legalized base plus smaller offsets, aiming to unlock compressed load/store encodings on RISC-V targets with compressed instruction support.

## Important APIs/Data Structures
- `pass_data_shorten_memrefs`: pass descriptor.
- `class pass_shorten_memrefs : public rtl_opt_pass`
  - `gate(function *)`: requires compressed support, `riscv_mshorten_memrefs`, and optimization.
  - `execute(function *)`
  - `analyze(basic_block)`
  - `transform(regno_map *, basic_block)`
  - `get_si_mem_base_reg(rtx, rtx *, bool *)`
- `regno_map`: hash map from base register number to reference count.

## Control Flow
For each basic block selected by `execute`, the pass first skips speed-optimized blocks and then runs `analyze`. Analysis scans `SET` instructions, looks for SImode memory operands of the form `PLUS(reg, offset)`, ignores zero stores, and counts candidate base-register use frequency when `REG_N_REFS(regno) >= 4`. `transform` rescans the block and, for heavily used bases, calls `targetm.legitimize_address` to synthesize a better base+offset shape, then replaces the memory address and rescans dataflow for the changed instruction. A temporary instruction sequence is emitted before the transformed instruction when address legalization needs new setup code.

## Dependencies
The pass depends on RTL/dataflow infrastructure, `targetm.legitimize_address`, compressed-target predicates, and reference statistics from `regstat_init_n_sets_and_refs`.

## Integration Points
- Exposed via `make_pass_shorten_memrefs`.
- Registered in `riscv-passes.def` after RTL store motion.
- Relies on compressed load/store legality from the generic target address legitimizer.

## Risks
The pass operates only on SImode memory references and explicitly avoids store-zero cases, so its profitability model is narrow. It also skips blocks optimized for speed and instead targets size-oriented regions, which means effectiveness depends on earlier block-level optimization decisions. Because it mutates addresses in place and emits auxiliary sequences, it must stay aligned with target address-legitimization invariants.

## Test/Build Signals
There are no local selftests. Regressions would show up as size/codegen changes on compressed targets, failed RTL verification after address rewriting, or missed compressed opportunities in size-focused builds.
