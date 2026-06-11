# Research: sources/bpf-next/arch/arm64/kernel/pi/patch-scs.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/patch-scs.c`
Purpose: early-boot patcher that rewrites PAC prologue/epilogue instructions into shadow-call-stack push/pop sequences by parsing `.eh_frame` DWARF CFI. Key symbols: `dynamic_scs_is_enabled`, `scs_patch()`, `scs_handle_fde_frame()`, `scs_patch_loc()`, local `eh_frame` layout, and DW_CFA / DW_EH_PE constants. Dependencies: `asm/scs.h`, cache-maintenance alternatives, `pi.h` error codes/macros, and little-endian instruction loads/stores. Integration: runs in the PI/relocation path before normal kernel services are available, using CFI `DW_CFA_negate_ra_state` as the PAC marker. Risks/study notes: parser is intentionally minimal and rejects unexpected augmentation/CFA encodings; patching assumes PACIASP/AUTIASP are 4 bytes before the RA-state opcode and relies on explicit I-cache/D-cache maintenance after text writes.
