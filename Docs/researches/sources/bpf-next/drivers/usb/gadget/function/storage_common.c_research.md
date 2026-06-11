# Research: sources/bpf-next/drivers/usb/gadget/function/storage_common.c

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/storage_common.c`
- Purpose: shared mass-storage gadget support code for descriptors plus LUN/backing-file management and sysfs-style attribute helpers.
- Important symbols/configuration: exported FS/HS/SS descriptor objects and arrays, `fsg_lun_open()`/`close()`, `fsg_lun_fsync_sub()`, `store_cdrom_address()`, and `fsg_show_*` / `fsg_store_*` attribute helpers for RO, nofua, file, cdrom, removable, inquiry string, and forced eject.
- Dependencies: VFS (`filp_open`, `file_path`, `vfs_fsync`), block layer helpers, USB composite/storage headers, and `storage_common.h` types/macros.
- Integration role: reusable backing-store logic for mass-storage functions; caller provides `struct fsg_lun` and an external `filesem` to serialize medium changes while descriptors come from the exported globals.
- Risks: `fsg_store_file()` removes a trailing newline by casting away `const` and mutating the caller buffer; open logic accepts regular files and block devices only; medium attribute changes rely on external semaphore discipline.
- Study notes: `fsg_lun_open()` derives logical block size from CD-ROM rules, block-device logical size, or a 512-byte default; unit-attention codes are updated on media insertion/removal transitions.
