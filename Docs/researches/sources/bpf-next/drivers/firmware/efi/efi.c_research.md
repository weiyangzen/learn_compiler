# Research: sources/bpf-next/drivers/firmware/efi/efi.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/efi.c`
- Purpose: central EFI subsystem state and sysfs registration. Parses cmdline options, exposes `/sys/firmware/efi`, registers generic efivar ops, processes config tables, reserves special regions, and offers helper APIs.
- Important symbols: global `struct efi efi`, `efi_runtime_disabled()`, `efi_config_parse_tables()`, `efi_mem_reserve()`, `efi_mem_desc_lookup()`, `efi_status_to_err()`, `efisubsys_init()`, `efi_find_mirror()`.
- Dependencies: EFI runtime/config table interfaces, memblock, sysfs/kobject, workqueues, platform devices, reboot notifier, optional ACPI SSDT loading/debugfs/OVMF/CocoSecret support.
- Integration role: root of the EFI firmware subsystem; many other files consume global table addresses, flags, workqueue, and exported helpers from here.
- Risks: very stateful early-init code. Table usability checks, random-seed consumption/zeroing, memreserve linked-list walking, and runtime-service masking all happen here; ordering bugs would have broad impact. `efi_mem_reserve_persistent()` mutates a firmware-visible linked list with only a spinlock around the list head update.
