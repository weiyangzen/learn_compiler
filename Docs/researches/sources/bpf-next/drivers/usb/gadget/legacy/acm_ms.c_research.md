# Research: sources/bpf-next/drivers/usb/gadget/legacy/acm_ms.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/acm_ms.c`
- Purpose: legacy composite gadget combining ACM serial and mass-storage functions into one configuration.
- Important symbols: `acm_ms_bind()`, `acm_ms_do_config()`, `acm_ms_unbind()`; static `device_desc`; `fsg_mod_data`/`FSG_MODULE_PARAMETERS()` configure mass-storage behavior.
- Dependencies/integration: acquires `"acm"` and `"mass_storage"` function instances through `functions.c`; mass-storage setup goes through `fsg_*` helpers and marks `opts->no_configfs = true`.
- Risks: partial-bind cleanup is manual and multi-stage; mass-storage common setup has several failure points (`set_num_buffers`, `set_cdev`, LUN creation); globals `f_acm`/`f_msg` assume a single composite instance.
- Study notes: this file is a thin policy layer over shared function libraries, mainly assembling descriptors, strings, OTG descriptors, and configuration order.
