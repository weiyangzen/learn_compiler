# Research: sources/gcc/gcc/config/nds32/nds32-utils.cc

## Purpose
This file is the NDS32 backend’s shared RTL utility layer. It provides small normalization and extraction helpers that other backend files use to reason about instruction structure, load/store addressing, doubleword register halves, branch operands, MAC operands, and vector immediates without duplicating RTL-shape logic.

## Important APIs/data structures
- Generic pattern helpers: `extract_pattern_from_insn`, `parallel_elements`, `parallel_element`.
- Load/store classifiers: `load_single_p`, `store_single_p`, `load_double_p`, `store_double_p`, `store_offset_reg_p`, `post_update_insn_p`, `immed_offset_p`.
- RTL extractors: `find_post_update_rtx`, `extract_mem_rtx`, `extract_base_reg`, `extract_offset_rtx`, `extract_shift_reg`.
- Compound-instruction helpers: `movd44_insn_p`, `extract_movd44_odd_reg`, `extract_mac_non_acc_rtx`, `divmod_p`.
- Branch helpers: `extract_branch_target_rtx`, `extract_branch_condition_rtx`.
- Vector-immediate helpers: `const_vector_to_hwint`, `nds32_valid_CVp5_p`, `nds32_valid_CVs5_p`, `nds32_valid_CVs2_p`, `nds32_valid_CVhi_p`.
- All of these operate on GCC RTL nodes (`rtx`, `rtx_insn`) rather than target-specific classes, making them shared infrastructure for predicates, schedulers, and emitters.

## Control flow
- Early helpers normalize PARALLEL handling. `parallel_element` supports negative indices, which later code uses heavily to ask for “last” micro-operations.
- Instruction classifiers rely on `get_attr_type (insn)` and sometimes `INSN_CODE (insn)` to distinguish singleword versus doubleword loads/stores and to identify post-update forms.
- `find_post_update_rtx` switches by instruction type:
  - for multiple load/store instructions it scans PARALLEL elements for `(set reg (plus ...))`
  - for single load/store/fload/fstore instructions it inspects the memory address code for `POST_INC`, `POST_DEC`, or `POST_MODIFY`
- `extract_mem_rtx`, `extract_base_reg`, and `extract_offset_rtx` peel several canonical RTL wrappers, including `UNSPEC`, `SIGN_EXTEND`, `ZERO_EXTEND`, `LO_SUM`, arithmetic `PLUS`, and post-modify addressing. They return the normalized memory, base register, or offset component used by higher-level predicates.
- `extract_shift_reg`, `extract_mac_non_acc_rtx`, and `extract_branch_*` isolate semantically relevant operands from combiner-generated or multi-form instruction patterns.
- `const_vector_to_hwint` serializes small vector constants into a single integer with endianness-aware lane order; the following `nds32_valid_CV*` predicates check whether the packed value fits specific NDS32 immediate formats.

## Dependencies
- GCC backend RTL infrastructure: `rtl.h`, `recog.h`, `insn-attr.h`, `tm-constrs.h`.
- Generated `TYPE_*` and `CODE_FOR_*` values, especially `TYPE_LOAD`, `TYPE_STORE`, `TYPE_MAC`, `TYPE_DIV`, `CODE_FOR_move_di`, `CODE_FOR_move_df`, `CODE_FOR_divmodsi4`, and `CODE_FOR_udivmodsi4`.
- Target macros including `TARGET_BIG_ENDIAN` and mode enums like `E_DImode`, `E_DFmode`, `E_V2HImode`, and `E_V4QImode`.
- Many other NDS32 backend files depend on these helpers, especially `nds32-pipelines-auxiliary.cc` and `nds32-relax-opt.cc`.

## Integration points
- Scheduling/hazard code uses these helpers to interpret producer/consumer RTL consistently.
- Predicate and expansion code uses them to classify addressing modes and extract operand pieces.
- Assembly printers and machine-description conditions can share the same structural interpretations via declarations in `nds32-protos.h`.
- Because these utilities encode canonical RTL expectations, they effectively define a contract for how NDS32-specific patterns should look after expansion and combine.

## Risks
- The helpers are assertion-heavy and assume canonical RTL shapes. Unexpected forms generally ICE via `gcc_assert`/`gcc_unreachable` instead of failing softly.
- `extract_base_reg` and `extract_offset_rtx` support a broad but finite set of addressing forms; adding new addressing expressions without updating these helpers will break downstream users.
- Negative-index handling in `parallel_element` is convenient but easy to misuse if callers do not understand whether the RTL vector order matches execution order; some callers compensate separately.
- Branch extraction handles `SET`, `CALL`, `PARALLEL`, and `COND_EXEC` special cases. New branch encodings would need explicit support.

## Test/build signals
- This file is foundational: if it breaks, many NDS32 backend translation units should fail to compile or later assert.
- Strong functional signals include scheduler tests, load/store multiple codegen, branch lowering, post-update addressing, MAC/divmod handling, and vector-constant instruction selection.
- Backend dumps showing normalized extracted operands indirectly validate these helpers because many higher-level predicates and passes depend on them.
