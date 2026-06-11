# Research: sources/bpf-next/arch/powerpc/platforms/cell/spu_base.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spu_base.c`
- Purpose: low-level physical SPU discovery, IRQ handling, sysfs device registration, SLB fault support, shutdown/crash handling, and global SPU list management.
- Important symbols: exported ops pointers `spu_management_ops` and `spu_priv1_ops`; global `cbe_spu_info[MAX_NUMNODES]`; IRQ handlers `spu_irq_class_{0,1,2}`; MM association via `spu_associate_mm()`; SLB helpers `spu_invalidate_slbs()`, `spu_flush_all_slbs()`, `spu_setup_kernel_slbs()`; init path `init_spu_base()`.
- Dependencies/config: depends on arch SPU register helpers (`spu_mfc_*`, interrupt helpers, `copro_calculate_slb`, `hash_page`), syscore shutdown, and optional `CONFIG_KEXEC_CORE` crash capture. Exports several interfaces consumed by `spufs`.
- Integration role: owns physical SPU objects and their sysfs presence, then hands execution callbacks to higher layers. `spufs` scheduling assumes this file has enumerated and initialized all hardware SPUs.
- Risks: mixed locking model is central: `spu_full_list_lock` plus `spu_full_list_mutex`, node-local `list_mutex`, per-SPU `register_lock`; IRQ handlers call callbacks into upper layers after snapshotting hardware state; several codepaths rely on exact saved/active MM semantics and hash fault behavior.
- Study notes: map the lifecycle in order: `init_spu_base()` -> `spu_enumerate_spus(create_spu)` -> IRQ registration -> sysfs device creation -> list insertion. The comments around list locking and MM association matter.
