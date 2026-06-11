# Research: sources/binutils-gdb/gas/config/tc-aarch64.h

Source group: `group-000175-0f4c55970192`
Grouped report: `Docs/researches/groups/group-000175-0f4c55970192_research.md`

## `sources/binutils-gdb/gas/config/tc-aarch64.h`
Purpose: target contract between generic GAS and the AArch64 backend implementation in `tc-aarch64.c`. It is almost entirely macro glue that teaches GAS how to parse, align, relocate, emit unwind data, and choose object-format behavior for AArch64.

Important symbols/configuration:
- `TARGET_ARCH`, `TARGET_FORMAT`, `TARGET_BYTES_BIG_ENDIAN`, `WORKING_DOT_WORD`, `DIFF_EXPR_OK`, `DOUBLESLASH_LINE_COMMENTS` define baseline assembler behavior.
- `struct aarch64_fix` and `TC_FIX_TYPE` extend generic fixups with operand-level context: `aarch64_inst *inst` and `enum aarch64_opnd opnd`.
- Pointer-auth and MTE unwind extensions are carried through `tc_fde_entry_extras`, `tc_cie_entry_extras`, `tc_output_cie_extra`, and equivalence/init macros. Defaults are key A and `memtag_frame_p = false`.
- Fragment/section tracking is AArch64-specific via `struct aarch64_frag_type`, `TC_FRAG_TYPE`, `HANDLE_ALIGN`, `md_cons_align`, and `struct aarch64_segment_info_type` with `mapstate` and `aarch64_instr_sequence`.
- ELF-only unwind/CFI extras include `TARGET_USE_GINSN`, `TARGET_USE_SCFI`, `SCFI_MAX_REG_ID`, `REG_FP/LR/SP`, and SFrame hooks such as `support_sframe_p`, `SFRAME_CFA_*`, and `sframe_get_abi_arch`.

Dependencies and integration role:
- Pulls ISA definitions from `opcode/aarch64.h`.
- Exposes many backend entry points that generic GAS invokes through macros: relocation forcing, symbol/section frobbing, align handling, DWARF register mapping, SCFI/SFrame queries, target-format selection.
- ELF/COFF conditionals materially change behavior, especially symbol copying, mapping symbols, unwind support, and target format strings.
- `TC_START_LABEL` and `mapping_state(MAP_DATA)` show integration with ARM/AArch64 mapping-symbol machinery for mixed code/data sections.

Risks and study notes:
- Behavior is macro-heavy and highly compile-time dependent; studying callsites in GAS core is necessary to see when hooks actually fire.
- `md_convert_frag` is fatal, so backend assumes no machine-specific frag conversion path exists.
- `OBJ_COPY_SYMBOL_ATTRIBUTES` intentionally avoids copying `st_other`; this matters for IFUNC resolver vs resolved symbol semantics.
- `TC_FORCE_RELOCATION_LOCAL` forces some local `BFD_RELOC_64/32` cases to stay relocatable, which is easy to miss if tracing relocation folding.
- Good follow-up files are `tc-aarch64.c` and generic GAS CFI/SFrame code, since this header mostly declares policy rather than implementing it.
