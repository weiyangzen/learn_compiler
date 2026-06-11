# Research: sources/bpf-next/drivers/usb/storage/sierra_ms.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/sierra_ms.c`
- Purpose: Sierra Wireless TRU-Install mode-management helper, deciding whether a composite device should stay in mass-storage mode or switch to modem mode.
- Important symbols/config: module param `swi_tru_install` supports normal logic, force-MS, or force-modem; `struct swoc_info` models the vendor response from `SWIMS_USB_REQUEST_GetSwocInfo`; `containsFullLinuxPackage()` gates whether Linux software exists on the virtual CD.
- Dependencies/integration: init hook `sierra_ms_init()` uses raw USB control messages, not storage transport, and returns `-EIO` after mode switching so enumeration restarts; it also publishes a read-only `truinst` sysfs attribute on the USB interface.
- Risks/study notes: logic is policy-driven and SKU-range based rather than generic; retry behavior is fixed at three attempts with `schedule_timeout_uninterruptible`; the sysfs attribute exposes live vendor info but cleanup/removal is not shown in this file.
