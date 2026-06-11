## `sources/binutils-gdb/gas/config/tc-arm.c`

This chunk is the core ARM/Thumb assembler backend path for advanced instruction families and final emission. It contains many `do_*` encoder handlers for NEON, VFP, MVE, CDE, crypto, CRC, BF16, PACBTI, and related ARMv8+/M-profile instructions; then the generic assembly pipeline (`opcode_lookup`, `md_assemble`, `output_inst`); then Thumb relaxation, alignment, ELF mapping/unwind support, and large static tables for registers, PSR names, condition codes, barriers, and the `insns[]` opcode database.

Important symbols and configuration:
- `inst` is the central mutable per-instruction state: operands, condition, encoding word(s), relocations, size, relax mode, predication type, and error status.
- Feature gating is pervasive via `ARM_CPU_HAS_FEATURE`, `mark_feature_used`, and architecture/fpu extension sets like `mve_ext`, `fpu_neon_ext_armv8`, `arm_ext_v8_3`, `pacbti_ext`, `arm_ext_cde`.
- Instruction-family helpers such as `neon_check_type`, `neon_select_shape`, `neon_three_same`, `neon_two_same`, `do_vfp_nsyn_opcode`, `do_vfp_cond_or_thumb`, and `parse_operands` are heavily relied on but defined elsewhere.
- Predication state is managed through `now_pred` and the FSM helpers `it_fsm_pre_encode`, `handle_pred_state`, `it_fsm_post_encode`, `new_automatic_it_block`, and `force_automatic_it_block_close`.
- The opcode table `insns[]` is macro-generated and binds textual mnemonics to operand patterns, architecture requirements, encoding templates, and encoder callbacks.

Dependencies and integration role:
- This file sits directly between parsed assembly text and emitted object code. `opcode_lookup` resolves mnemonics plus condition/type suffixes; `md_assemble` checks architecture mode, parses operands, calls the selected encoder, records used ISA extensions, and emits bytes/relocations through `output_inst`.
- It depends on GAS fragment/fixup machinery (`fragS`, `fixS`, `frag_more`, `fix_new_exp`, `frag_var`) and BFD relocation enums for final object encoding and later linker processing.
- ELF-only paths add mapping symbols, unwind sections, and section typing (`arm_elf_change_section`, unwind helpers, `arm_init_frag`).
- Relaxation support for variable-width Thumb encodings is split across `output_relax_insn`, `md_convert_frag`, `arm_relax_frag`, and `md_pcrel_from_section`.

Notable behavior in this visible chunk:
- NEON/MVE/VFP encoders often start from generic helpers, then rewrite bits manually for special encodings like FP16 FMLA/FMLS, dot product, complex arithmetic (`vcmla`, `vcadd`), BF16 (`vdot`, `vmmla`), and MVE/CDE custom ops.
- `do_neon_mov` is a large disambiguator for many `VMOV` forms, including ARM-register/scalar/vector/VFP/immediate/systematic special cases.
- The IT/VPT FSM enforces many architecture-specific predication legality rules and also auto-synthesizes IT blocks in some Thumb modes.
- Register naming is broad: core ARM, banked, VFP/NEON, pseudo registers, iWMMXt, and newer system registers.
- `insns[]` is the authoritative static dispatch table, including old aliases, deprecated forms, and variant-specific instruction availability.

Risks and maintenance concerns:
- This code is highly stateful and bit-level; small mistakes in `inst.instruction` masking/shifting can silently misencode instructions.
- Predication legality is complex and split across opcode tags, encoder overrides, and FSM state; regressions here are easy.
- Many mnemonics share encoders across ARM/Thumb/NEON/VFP/MVE forms, so changes must preserve shape/type disambiguation.
- Relaxation logic mixes symbolic reachability, Thumb interworking, and relocation bias rules; branch/addressing bugs can appear only at link-time or on specific symbol visibilities.
- The macro-built opcode table is dense and hard to audit manually; encoder/operand mismatches are a practical review target.

Study notes:
- Best reading path in this chunk is `opcode_lookup` -> `md_assemble` -> selected `do_*` encoder -> `output_inst`.
- For conditional execution issues, focus on `enum opcode_tag` plus the IT/VPT FSM.
- For ISA coverage, use `insns[]` as the index and map each mnemonic family back to its encoder.
- For object-generation behavior, follow `fix_new_arm`, `md_convert_frag`, `arm_relax_frag`, `arm_handle_align`, and unwind table builders.
