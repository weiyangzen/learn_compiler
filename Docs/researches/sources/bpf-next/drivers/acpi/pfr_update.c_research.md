# Research: sources/bpf-next/drivers/acpi/pfr_update.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pfr_update.c`
Purpose: ACPI Platform Firmware Runtime Update driver. It stages firmware update capsules into a firmware-provided buffer and triggers runtime update actions via `_DSM`.

Important symbols/configuration:
- `_DSM` GUID `pfru_guid` plus image-type GUIDs for code injection and driver update capsules.
- `struct pfru_device` tracks revision, index, parent, and miscdevice.
- IOCTLs support capability query, revision selection, and `START_STAGE` / `START_ACTIVATE` / combined action.
- Write path copies a user-provided EFI capsule into a shared communication buffer.

Dependencies/integration:
- Probes ACPI HID `INTC1080`.
- Consumes UEFI capsule headers (`efi_manage_capsule_*`) and UAPI structs from `<uapi/linux/pfrut.h>`.
- Calls `_DSM` query functions for capabilities and communication buffer address before writes.

Risks:
- Capsule parsing in `applicable_image()` assumes the provided buffer contains enough structured data; there is no explicit length walk beyond format-derived offsets.
- `query_capability()` copies variable-length firmware buffers directly into fixed UAPI fields shown only indirectly here; safety depends on struct sizing in the UAPI header.
- Only revision 1 or 2 DSM interfaces are accepted.
- A successful write only means buffer staging plus local version check succeeded, not that update execution has occurred.

Study notes:
- The write path prefilters “downgrade” images by comparing payload runtime/SVN versions against firmware-reported capability data.
- Firmware buffer is mapped with `memremap(..., MEMREMAP_WB)` and fully populated via `copy_from_iter_full()`.
- Activation/staging control is separate from payload upload.
