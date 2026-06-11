# Research: sources/bpf-next/arch/powerpc/platforms/ps3/setup.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/setup.c`
- Purpose: PS3 machine setup and machine descriptor wiring. Initializes firmware version state, preallocated platform buffers, power control hooks, MMU bootstrap helpers, sysfs exposure, and `ppc_md` callbacks.
- Important symbols/config: exported `ps3_gpu_mutex`; `ps3_get_firmware_version()` and `ps3_compare_firmware_version()` expose parsed version data from `lv1_get_version_info()`. Early parameters `ps3fb=` and `ps3flash=` resize/disable preallocations when `CONFIG_FB_PS3*` or `CONFIG_PS3_FLASH*` are enabled.
- Dependencies/integration: installs platform ops via `define_machine(ps3)`; calls into `ps3_spu_set_platform()`, `smp_init_ps3()`, `ps3_os_area_*()`, `ps3_mm_*()`, and shutdown/sys-manager hooks. `ps3_setup_sysfs()` publishes `/sys/firmware/ps3/fw-version`.
- Risks/study notes: DABR setup filters bits down to what LV1 accepts. Panic path spins forever in `lv1_pause(1)` after stopping CPUs. Preallocation uses `memblock_alloc_or_panic()`, so configuration errors fail hard during early boot.
