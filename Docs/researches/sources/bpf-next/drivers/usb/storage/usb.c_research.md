# Research: sources/bpf-next/drivers/usb/storage/usb.c

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/usb.c`
- Purpose: main usb-storage core driver: module parameters, unusual-device metadata table, PM/reset hooks, probe/disconnect lifecycle, device/resource setup, control thread, quirk parsing, and SCSI host scan scheduling.
- Important symbols/configuration: `delay_use` module param with custom parser/formatter, `quirks` param, `us_unusual_dev_list`, `usb_stor_control_thread()`, `usb_stor_adjust_quirks()`, `usb_stor_probe1()/probe2()`, `storage_probe()`, `usb_storage_driver`.
- Dependencies: `usb.h`, `transport.h`, `protocol.h`, `scsiglue.h`, `initializers.h`, optional `uas-detect.h`, and `usual-tables.c`’s `usb_storage_usb_ids`.
- Integration role: central orchestration layer that interprets `unusual_devs.h`, configures transport/protocol function pointers, owns `struct us_data`, starts the per-device control kthread, and hands devices to the SCSI core.
- Risks: the `quirks=` parser overrides kernel tables at runtime using single-letter flags; this is powerful and easy to misconfigure.
- Risks: probe is split into `probe1` and `probe2`; callers must ensure transport/protocol callbacks are set before `probe2`, or host setup fails.
- Risks: the control thread serializes one SCSI command via `us->srb`; abort and disconnect semantics depend on `dev_mutex`, host lock usage, and completion signaling matching transport-layer expectations.
- Study notes: generic usb-storage declines devices that `uas_use_uas_driver()` accepts, and also ignores devices listed by subdriver-specific tables via `usb_usual_ignore_device()`.
