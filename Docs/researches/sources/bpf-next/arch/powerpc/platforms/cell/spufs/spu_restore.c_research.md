# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_restore.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_restore.c`
- Purpose: SPU-side microcode implementing the architectural context-restore sequence after being loaded onto an SPU.
- Important symbols: restore helpers such as `fetch_regs_from_mem()`, `restore_upper_240kb()`, `restore_fpcr()`, `restore_srr0()`, `restore_complete()`, and `main()`.
- Dependencies/config: compiled by SPU toolchain, not host compiler. Depends on SPU intrinsics, `struct spu_lscsa`, and helpers from `spu_utils.h`.
- Integration role: part of the embedded save/restore mechanism generated into headers and used by host-side context switch code.
- Risks: self-modifies the exit sequence in `restore_complete()` based on saved stopped status, so exact binary layout matters; command opcodes are literal numbers; comments document architecture steps and are part of the spec here.
- Study notes: treat it as firmware, not kernel C. The numbered comments align to the Cell SPU context-restore protocol.
