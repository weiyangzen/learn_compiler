# Research: sources/bpf-next/drivers/usb/gadget/legacy/mass_storage.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/mass_storage.c`
- Purpose: thin legacy composite wrapper that instantiates the `mass_storage` USB function and exposes it as a standalone gadget driver.
- Important symbols/config: `msg_device_desc` sets default VID/PID and one configuration; `mod_data` plus `FSG_MODULE_PARAMETERS()` expose file-backed storage parameters; `fsg_num_buffers` is compile-time or debug-file configurable buffering depth.
- Dependencies/integration: entirely depends on `f_mass_storage.h` helpers such as `fsg_config_from_params()`, `fsg_common_set_*()`, `fsg_common_create_luns()`, and composite helpers like `usb_get_function_instance("mass_storage")`, `usb_add_config()`, `usb_add_function()`.
- Risks: wrapper owns OTG descriptor allocation and mass-storage common cleanup ordering; failure paths must remove LUNs, buffers, and function instances in the right order; `f_msg`/`fi_msg` are global singleton state, so this is module-global not multi-instance.
- Study notes: focus on `msg_bind()` and `msg_do_config()`; the real transport/protocol logic is intentionally not here.
