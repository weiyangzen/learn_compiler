# Research: sources/bpf-next/drivers/usb/gadget/function/f_mass_storage.h

Source group: `group-003416-2bd1f76225cb`
Grouped report: `Docs/researches/groups/group-003416-2bd1f76225cb_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_mass_storage.h`
- Purpose: public configuration/API header for the mass-storage gadget function.
- Important configuration types: `struct fsg_module_parameters` mirrors module/configfs knobs per LUN; `struct fsg_lun_config` and `struct fsg_config` describe runtime LUN/function configuration; `struct fsg_opts` / `struct fsg_lun_opts` are configfs instance state.
- Important macros: `FSG_MODULE_PARAMETERS()` and helpers generate module parameter declarations for backing files, RO/removable/CD-ROM/FUA behavior, LUN count, stall support, and optionally `num_buffers` under `CONFIG_USB_GADGET_DEBUG_FILES`.
- Exported integration surface: declarations for common setup/teardown helpers such as `fsg_common_set_num_buffers()`, `fsg_common_create_lun[s]()`, `fsg_common_set_cdev()`, and `fsg_config_from_params()`.
- Dependencies: `linux/usb/composite.h` plus `storage_common.h` for LUN limits, inquiry string sizing, and shared storage-layer types.
- Risks and study notes: several booleans in `struct fsg_lun_config` are `char`, so callers rely on convention rather than strong typing. This header is the map for how legacy module parameters, configfs instances, and the shared `fsg_common` implementation fit together.
