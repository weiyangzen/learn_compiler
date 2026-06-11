# Research: sources/bpf-next/arch/powerpc/kexec/core_64.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/core_64.c`
- Purpose: PPC64 non-crash kexec path. It validates load segments, copies segments during the final jump, coordinates CPU shutdown, switches to static stack/PACA state, and updates exported boot metadata in the live device tree.
- Important symbols/config:
  - `machine_kexec_prepare()` rejects segments overlapping kernel end (`__pa(_end)`) or PCI TCE tables from OF properties `linux,tce-base`/`linux,tce-size`.
  - `copy_segments()` walks the kexec indirection list with MMU off using `IND_*` flags.
  - `kexec_copy_flush()` snapshots segment ranges on-stack, copies pages, then `flush_icache_range()` on destinations.
  - SMP path centers on `kexec_smp_down()`, `kexec_prepare_cpus_wait()`, `wake_offline_cpus()`, `kexec_prepare_cpus()`, plus `kexec_all_irq_disabled`.
  - `default_machine_kexec()` selects `copy_with_mmu_off` based on Book3E vs radix/LPAR state, moves to `kexec_stack` and `kexec_paca`, optionally `uv_unshare_all_pages()`, then calls assembly `kexec_sequence()`.
  - `export_htab_values()` late-populates `/chosen` with `linux,htab-base` and `linux,htab-size` under `CONFIG_PPC_64S_HASH_MMU`.
  - `update_cpus_node()` rebuilds `/cpus` CPU subnodes in an FDT from the current OF tree.
- Dependencies/integration:
  - Tied to OF/libfdt, PACA, firmware feature probes, platform hooks `ppc_md.kexec_cpu_down`, and assembly helper `kexec_sequence`.
  - `update_cpus_node()` is reused by crash hotplug code in `crash.c`/`file_load_64.c`.
- Risks:
  - Very stateful late-stage code: after `copy_segments()` dynamic memory is forbidden.
  - CPU wait loops can hang if online/present bookkeeping is inconsistent.
  - FDT `/cpus` logic assumes no nested CPU subnodes.
- Study notes:
  - Follow the transition from normal kernel context to static stack/PACA and finally `kexec_sequence()`.
  - Compare the MMU-off decision with Book3S radix/hash and LPAR restrictions.
