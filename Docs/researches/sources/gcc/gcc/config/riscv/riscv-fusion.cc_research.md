# Research: sources/gcc/gcc/config/riscv/riscv-fusion.cc

## Purpose
This file implements the RISC-V macro-fusion policy used by scheduling. It decides whether two adjacent RTL instructions should be kept together because the target can execute them as a fused pair or gains from pairing them tightly.

## Important APIs/Data Structures
- `riscv_macro_fusion_p()`: returns whether any fusion pair is enabled.
- `riscv_macro_fusion_pair_p(rtx_insn *prev, rtx_insn *curr)`: the core pair-classification hook.
- `riscv_fusion_enabled_p(enum riscv_fusion_pairs)`: bitmask test against `riscv_get_fusible_ops()`.
- Helper recognizers:
  - `riscv_set_is_add`
  - `riscv_set_is_addi`
  - `riscv_set_is_adduw`
  - `riscv_set_is_shNadd`
  - `riscv_set_is_shNadduw`
- Uses `single_set`, register numbers, address decomposition, and `UNSPEC` tags to classify patterns.

## Control Flow
The file first rejects fusion entirely if no fusible operations are enabled or if `prev` is already in a scheduling group. It then extracts simple `SET` patterns from `prev` and `curr` and tests them against a sequence of fusion families. Recognized families include zero-extension idioms, indexed loads, expanded load-address patterns, preincrement loads, `lui`/`auipc` plus add/load combinations, aligned store pairs, bitfield extract idioms, and several bitmanip/ALU idioms. The first matching family returns `true`; otherwise the pair is not fused.

## Dependencies
The file depends on RTL infrastructure, instruction codes from `insn-config.h`, recognizer support from `recog.h`, and target declarations in `riscv-protos.h`. It also depends on the `enum riscv_fusion_pairs` bit definitions declared in `riscv-protos.h`.

## Integration Points
- Implements the target scheduler hook for macro fusion.
- Consumes `riscv_get_fusible_ops()` to honor per-core fusion policy.
- Reuses helper functions such as `extract_base_offset_in_addr` from the target interface.

## Risks
This logic is pattern-sensitive and order-sensitive. A wrong register comparison or incorrect `UNSPEC` test can misclassify pairs and distort scheduling quality. Some cases intentionally rely on `can_create_pseudo_p()` or exact destination register identity, so scheduler phase differences can change behavior. There is also at least one visually suspicious condition in the cache-aligned store case where the base-register equality check is inverted, making this area worth extra scrutiny.

## Test/Build Signals
There are no local selftests in this file. Regressions would show up as scheduling changes, missed fusion opportunities, or incorrect grouping on cores that advertise fusible operations. Dump output strings such as `RISCV_FUSE_*` provide a manual debugging signal during scheduler dumps.
