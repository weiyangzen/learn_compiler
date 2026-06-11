# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/base.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/base.c`
- Purpose: central NVKM device registry and bring-up/teardown code, plus the chipset-to-subdevice constructor database for a very large set of NVIDIA GPUs.
- Important symbols: global `nv_devices` list guarded by `nv_devices_mutex`; hundreds of `static const struct nvkm_device_chip` tables map chipset IDs to constructor functions and instance bitmasks; `nvkm_device_ctor()` maps BAR0 PRI, normalizes endianness, identifies chipset/card type from `boot0`, handles `NvChipset` override and `NvEnableUnsupportedChipsets`, derives crystal frequency from straps, instantiates subdevices via `core/layout.h` macros, and installs interrupts; `nvkm_device_init()/fini()/del()` coordinate whole-device lifecycle, subdevice ordering, ACPI hooks, interrupt arm/unarm, and rollback.
- Dependencies/integration: this is the integration hub for almost every NVKM subdevice family. It depends on option parsing, BIOS/therm/devinit/top/fb helpers, ACPI hooks, interrupt infrastructure, and the generated layout macros that know which `device->ptr` member corresponds to each subdevice type.
- Risks/study notes: this file is extremely ABI- and ordering-sensitive. Visible sharp edges include raw register probing during endianness detection, long switch tables that must stay synchronized with constructor availability, and macro-driven subdevice instantiation that is hard to reason about without `core/layout.h`. For study, focus on `nvkm_device_ctor()`, the `NVKM_LAYOUT_*` macros, and lifecycle ordering before reading individual chipset tables.
