# Research: sources/bpf-next/drivers/usb/gadget/function/f_mass_storage.c

Source group: `group-003416-2bd1f76225cb`
Grouped report: `Docs/researches/groups/group-003416-2bd1f76225cb_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_mass_storage.c`
- Purpose: USB Mass Storage composite function. It exposes one or more file-backed LUNs to the host and translates USB Bulk-Only Transport CBWs into SCSI command handling against backing files.
- Core state: `struct fsg_common` owns gadget/thread/buffer/LUN state, exception state, ep0 bookkeeping, and shared synchronization; `struct fsg_dev` is the per-function USB-facing wrapper with bulk endpoints and enable flags.
- Data path: a kernel thread (`fsg_main_thread`) runs the command loop: receive CBW, parse SCSI (`do_scsi_command()`), move data with a circular `fsg_buffhd` pipeline, finish with CSW. `do_read()` and `do_write()` perform file I/O with `kernel_read()` / `kernel_write()`.
- Control path: `fsg_setup()` handles Mass Storage class requests (`US_BULK_RESET_REQUEST`, `US_BULK_GET_MAX_LUN`). Long-running ep0 work is deferred via exception states and `ep0_req_tag` so stale setup requests do not get a late status stage.
- Important protocol helpers: `check_command()` validates CDB size/LUN/mask/data direction; `finish_reply()` enforces BOT short-packet/stall behavior; `send_status()` emits the CSW; `received_cbw()` validates CBW framing and meaning.
- Integration role: binds as a `usb_function`, allocates/describes endpoints in `fsg_bind()`, switches endpoint state in `do_set_interface()`, and exposes both sysfs/device attributes and configfs-backed LUN management.
- Dependencies visible here: Linux USB composite/gadget APIs, file VFS APIs, `storage_common.h` LUN helpers (`fsg_lun_*`, sense codes, descriptors), `configfs.h`, and a large amount of SCSI opcode/constants infrastructure.
- Risks and study notes: this file is highly stateful and concurrency-heavy. Key hazards are exception races, endpoint halt/reset edge cases, backing-file lifetime under `filesem`, and host-quirk handling in `check_command()`. For study, follow `fsg_main_thread()`, `do_scsi_command()`, `handle_exception()`, then the configfs/sysfs creation path.
