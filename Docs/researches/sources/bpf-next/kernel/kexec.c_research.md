# Research: sources/bpf-next/kernel/kexec.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kexec.c`
- Purpose: implementation of the legacy `kexec_load` syscall and compat variant, including image allocation, segment validation/copying, crash-kernel handling, and final installation of the loaded image.
- Important symbols/configuration: allocation/setup in `kimage_alloc_init()`; load/install flow in `do_kexec_load()`; permission and flag validation in `kexec_load_check()`; native and compat syscall entrypoints. `CONFIG_CRASH_DUMP`, `CONFIG_CRASH_HOTPLUG`, and `CONFIG_COMPAT` materially alter paths.
- Dependencies: `kexec_internal.h` helpers such as `do_kimage_alloc_init()`, `sanity_check_segment_list()`, `kimage_alloc_control_pages()`, `machine_kexec_prepare()`, `kimage_load_segment()`, `machine_kexec_post_load()`, plus security hooks and lockdown checks.
- Integration role: generic kernel-side loader for kexec images; architecture code plugs into prepare/post-load and later actual reboot execution.
- Risks: crash-kernel loading writes directly into reserved memory and is serialized with `kexec_trylock()`. Segment validation and architecture checks are security-critical. Swap/control page allocation failures leave partial state that must be unwound carefully.
- Study notes: uninstall is encoded as `nr_segments == 0`. The compat syscall manually translates `compat_kexec_segment` entries instead of using a generic helper.
