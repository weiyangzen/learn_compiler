# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_save.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_save.c`
- Purpose: SPU-side microcode implementing the architectural context-save sequence.
- Important symbols: `save_event_mask()`, `save_tag_mask()`, `save_upper_240kb()`, `save_fpcr()`, `spill_regs_to_mem()`, `enqueue_sync()`, `save_complete()`, and `main()`.
- Dependencies/config: same SPU toolchain/firmware context as `spu_restore.c`; uses helpers from `spu_utils.h`.
- Integration role: complementary embedded binary for saving an SPU context back into the host-visible CSA.
- Risks: uses literal MFC opcodes and assumes exact LS/CSA layout; `main()` should never practically return.
- Study notes: the save/restore pair are symmetric by design. Reading both together shows what state is treated as architecturally essential.
