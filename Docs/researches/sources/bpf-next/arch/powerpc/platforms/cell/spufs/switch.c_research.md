# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/switch.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/switch.c`
Purpose: host-side SPU context save/restore engine for Cell SPUs, implementing the Book IV sequence across PPE-managed MMIO, DMA, interrupt masking, and SPU-side helper programs (`spu_save_code`, `spu_restore_code`).

Important symbols/configuration: the file is structured as stepwise helpers for save/restore (`save_*`, `restore_*`, `harvest()`, `quiece_spu()`, `__do_spu_save()`, `__do_spu_restore()`), with polling macros `POLL_WHILE_TRUE/FALSE`, exported entry points `spu_save()` and `spu_restore()`, and CSA initializers `spu_init_csa()/spu_fini_csa()`. State is split across `struct spu_state` subregions (`prob`, `priv1`, `priv2`, `lscsa`) and mirrored through MMIO register helpers from `asm/spu*.h`.

Dependencies: heavy dependence on SPU register layouts and helper accessors (`spu_int_mask_*`, `spu_mfc_sr1_*`, `spu_tlb_invalidate`, `spu_setup_kernel_slbs`, `spu_cpu_affinity_set`), endian MMIO (`in_be32/64`, `out_be32/64`), Linux IRQ synchronization, and embedded SPU save/restore blobs from included headers.

Integration role: this is the core low-level context-switch substrate behind `spufs`, bridging Linux task/context management to actual SPU hardware state. `spu_save()` can panic on unexpected failures; `spu_restore()` always performs `harvest()` first to normalize hardware before replaying saved state.

Risks: several steps are intentionally stubbed (`acquire_spu_lock`, user mapping inhibit/restore, watchdogs, some pending-interrupt handling), so correctness depends on external serialization and incomplete spec coverage. Poll loops can sleep via `yield()`, which is unusual in low-level sequencing. `spu_save()` discards nonfatal return codes 2/6 by always returning 0 after possible panic, so callers only get success/fatal behavior. Hardware sequencing is brittle: ordering barriers (`eieio`, `mb`, `iobarrier_*`) and exact channel/register reset values matter.

Study notes: read it as three phases per direction: quiesce/reset, CSA register snapshot/replay, LSCSA/SPU-assisted memory/register transfer. Track how `csa->priv2.mfc_control_RW` is mutated to preserve DMA queue/decrementer semantics, and how `lscsa->stopped_status` encodes post-restore stop-state reconstruction instead of patching SPU restore code.
