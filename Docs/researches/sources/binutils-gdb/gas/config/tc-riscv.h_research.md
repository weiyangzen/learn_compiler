# Research: sources/binutils-gdb/gas/config/tc-riscv.h

Source group: `group-000195-185379d6dc82`
Grouped report: `Docs/researches/groups/group-000195-185379d6dc82_research.md`

## `sources/binutils-gdb/gas/config/tc-riscv.h`
- Purpose: target header binding RISC-V backend behavior into GAS and defining target-specific fragment/segment metadata.
- Key target config: `TARGET_ARCH bfd_arch_riscv`, dynamic `TARGET_FORMAT`, `WORKING_DOT_WORD 1`, `LOCAL_LABELS_FB 1`, printable fake DWARF label naming via `FAKE_LABEL_NAME`/`FAKE_LABEL_CHAR`, and big-endian default guarded by `TARGET_BYTES_BIG_ENDIAN`.
- Relaxation/alignment policy: installs `md_relax_frag`, `md_do_align`, `HANDLE_ALIGN`, `MAX_MEM_FOR_RS_ALIGN_CODE`, and disables assembler-side adjustment of fixups (`tc_fix_adjustable(fixp) 0`, `md_allow_local_subtract(l,r,s) 0`) so linker relaxation can own same-section deltas and text-layout-sensitive relocations.
- Relocation policy macros: `EXTERN_FORCE_RELOC`, `TC_FORCE_RELOCATION_SUB_SAME`, `TC_FORCE_RELOCATION_SUB_LOCAL`, `TC_VALIDATE_FIX_SUB`, `TC_FORCE_RELOCATION_LOCAL`, and `DIFF_EXPR_OK` together force relocation preservation, especially for code sections and shared-library visibility.
- Extra fix metadata: `struct riscv_fix` stores `source_macro`; `TC_FIX_TYPE` and `TC_INIT_FIX_DATA` make this available on every fixup so `md_apply_fix` can detect macro-originated relaxable sequences such as `la`/`lga`.
- Debug/ELF integration: wires `riscv_cfi_frame_initial_instructions`, DWARF register numbering, section-change/final-processing hooks, fixed-advance-PC for DWARF line info, symbolic attribute conversion, and object-attribute v1 support.
- Segment/frag metadata: `struct riscv_segment_info_type` tracks mapping state, active RVC state, last 16-bit instruction, and current arch mapping symbol; `struct riscv_frag_type` tracks first/last mapping symbols per frag; these are required by the mapping-symbol/alignment machinery in `tc-riscv.c`.
- Risks/study notes: many backend invariants are encoded as macros here rather than in C logic, so behavioral changes often require synchronized edits in both `.h` and `.c`; the forced-relocation defaults are intentionally conservative and central to relaxation correctness, so they are high-impact if altered.
