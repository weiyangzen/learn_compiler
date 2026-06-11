# Research: sources/bpf-next/arch/arm/mach-exynos/firmware.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/firmware.c`
- Purpose: secure-firmware integration layer for Exynos idle, suspend, secondary CPU boot, boot-vector programming, and secure L2/CP15 restore handling.
- Important symbols: `exynos_firmware_ops`, `exynos_do_idle()`, `exynos_suspend()/resume()`, `exynos_cpu_boot()`, `exynos_set/get_cpu_boot_addr()`, `exynos_secure_firmware_available()`, `exynos_l2_write_sec()`, `exynos_set_boot_flag()/clear_boot_flag()`.
- Dependencies/integration/risk: uses `exynos_smc()` command ABI from `smc.h`, sysram non-secure window, `register_firmware_ops()`, and outer-cache hooks; SoC-specific register offsets and special cases (`exynos4412`, `exynos3250`, `google,manta`) are correctness-critical and easy to regress.
