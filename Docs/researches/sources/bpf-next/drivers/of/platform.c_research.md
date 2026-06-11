# Research: sources/bpf-next/drivers/of/platform.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/platform.c`
- Purpose: turns DT nodes into Linux `platform_device`/AMBA devices, supports bulk population/depopulation, default arch init-time population, and dynamic reconfig notifications.
- Important symbols/config: `of_device_alloc/add/register`, `of_platform_device_create()`, `of_platform_populate()`, `of_platform_default_populate()`, `of_platform_depopulate()`, `devm_of_platform_populate()`, notifier `of_platform_notify()`. Heavy `CONFIG_OF_ADDRESS` split and `CONFIG_ARM_AMBA` path.
- Dependencies/integration: uses OF address/resource APIs, MSI/domain setup, NUMA node derivation, fw_devlink interaction, reserved-memory special cases, `/firmware` and simple-framebuffer population, and root flags `OF_POPULATED[_BUS]`.
- Risks/study notes: population flags are critical for idempotence and safe dynamic add/remove; bus probing differs from generic populate by strict compatible requirements; default init path has special PPC display logic and x86/EFI framebuffer suppression via `sysfb_disable()`.
