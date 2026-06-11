# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-flash.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-flash.c`
- Purpose: Sysfs-driven OPAL firmware update path for loading a candidate image, validating it, managing temporary image state, and requesting flash-on-reboot.
- Important symbols/config: global image/update state structs, `image_data_write()` for the binary `image` file, control attributes `validate_flash`, `manage_flash`, `update_flash`, and message helper `opal_flash_update_print_message()`.
- Dependencies/integration: uses OPAL flash APIs (`opal_validate_flash`, `opal_manage_flash`, `opal_update_flash`), SG list generation for vmalloc buffers, sysfs binary/regular attributes under `opal_kobj`, and page reservation on the vmalloc buffer.
- Risks/study notes: state is global and mutex-protected, image size is taken from a big-endian header in the incoming buffer, and update requests persist until cancelled or rebooted. The page-reservation/pinning and explicit cancel-on-new-image logic are the most operationally relevant details.
