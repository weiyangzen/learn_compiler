# Research: sources/gcc/gcc/config/riscv/thead.cc

## Purpose
This file implements T-Head-specific RISC-V backend support, primarily for XTheadMemIdx, XTheadVector opcode rewriting, mempair save/restore fusion, and XTheadInt register-save helpers. It is the executable backend logic behind several T-Head target hooks and assembly helpers.

## Important APIs/Data Structures
- Mempair helpers: `th_mempair_output_move`, `th_mempair_operands_p`, `th_mempair_order_operands`, `th_mempair_prepare_save_restore_operands`, `th_mempair_save_restore_regs`.
- Address classifiers: `th_memidx_classify_address_modify`, `th_memidx_classify_address_index`, `th_classify_address`, plus legality probes `th_memidx_legitimate_modify_p` and `th_memidx_legitimate_index_p`.
- Emission helpers: `th_memidx_output_modify`, `th_memidx_output_index`, `th_fmemidx_output_index`, `th_output_move`.
- Assembler integration: `th_asm_output_opcode` and `th_print_operand_address`.
- XTheadInt state: `th_int_regs`, `th_int_get_mask`, `th_int_get_save_adjustment`, `th_int_adjust_cfi_prologue`.

## Control Flow
- Address flow starts by unpacking RTL addresses (`split_plus`, `extract_base_offset_in_addr`) and classifying them into T-Head-specific forms such as register writeback or scaled register index.
- Mempair fusion checks whether two loads/stores are consecutive, same-base, non-overlapping, suitably aligned, and expressible in the reduced immediate encoding. If so, operands may be reordered and emitted as fused save/restore or load/store pair sequences.
- `th_output_move` is a top-level selector: it inspects source/destination RTL shape and mode, then tries indexed, modify, or floating indexed T-Head forms in priority order.
- `th_asm_output_opcode` rewrites generic vector opcodes into `th.*` spellings by inspecting `current_output_insn` attributes such as `TYPE_VSETVL`, `TYPE_VLDE`, `TYPE_VSTS`, `TYPE_VNCLIP`, `TYPE_VMPOP`, and others.
- XTheadInt helpers analyze a general-purpose register save mask and derive the specific contiguous push/pop register subset and DWARF notes needed for the custom integer save instructions.

## Dependencies
- Depends on generic RISC-V backend types and helpers from `riscv-protos.h`, address classification structures, register predicates, `output_asm_insn`, and machine attributes like `get_attr_type`.
- Uses backend-global state such as `TARGET_XTHEADMEMIDX`, `TARGET_XTHEADFMEMIDX`, `TARGET_XTHEADINT`, `TARGET_64BIT`, and `riscv_slow_unaligned_access_p`.
- Requires matching MD patterns and insn attributes for all referenced `TYPE_*` values and emitted T-Head opcodes.

## Integration Points
- Supports address legitimacy and assembly printing paths used by the main RISC-V backend when T-Head extensions are enabled.
- Couples directly to vector code generation by rewriting opcode spellings based on instruction attributes rather than separate patterns.
- Provides prologue/epilogue support for T-Head integer push/pop save sequences and mempair stack traffic.

## Risks
- Address classification is subtle and mode-sensitive; a small RTL-pattern mistake can invalidate legal addresses or generate wrong opcodes.
- `th_asm_output_opcode` relies on string surgery plus instruction attributes, which is fragile against opcode spelling changes in generic vector output.
- Many routines assume validated inputs and use `gcc_assert`/`gcc_unreachable`, so integration drift tends to fail hard.
- The 32-bit-only XTheadInt save-mask path and T-HeadMemIdx enablement are configuration-sensitive and easy to regress in limited test matrices.

## Test/Build Signals
- RISC-V T-Head codegen tests for memidx addressing, fused mempairs, vector opcode spelling, and custom save/restore sequences are the main signal.
- Build-time failures appear if instruction attributes or address-info enums drift.
- Assembly-diff tests are especially valuable here because much of the file's behavior is textual opcode selection and operand formatting.
