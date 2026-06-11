# Research: sources/binutils-gdb/gdb/arch/arm-get-next-pcs.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arm-get-next-pcs.c`
- Purpose: shared ARM/Thumb software single-step engine computing possible successor PCs, including special handling for atomic LDREX/STREX sequences and Thumb IT blocks.
- Important symbols: constructor `arm_get_next_pcs_ctor`, atomic-sequence scanners, `thumb_get_next_pcs_raw`, `arm_get_next_pcs_raw`, top-level `arm_get_next_pcs`.
- Dependencies/integration: relies heavily on helpers/macros from `arm.h`, register access from `common-regcache`, and target-provided ops (`read_mem_uint`, `syscall_next_pc`, `addr_bits_remove`, `is_thumb`, optional `fixup`).
- Risks: logic is heuristic and incomplete by design; if sequence recognition misses a PC-changing instruction or kernel helper quirk, single-step correctness can fail. Many assumptions are hard-coded: max atomic-sequence length 16, at most one conditional branch, no IT-block atomic support.
- Study notes: this is core control-flow prediction code for ARM software stepping; the separation between raw computation and `fixup` hooks is important.
