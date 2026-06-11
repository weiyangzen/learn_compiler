# Research: sources/bpf-next/include/linux/usb_usual.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb_usual.h`
Purpose: unusual-device quirk flag interface for USB storage/libusual. Important symbols: `US_DO_ALL_FLAGS` macro list materializing `US_FL_*` enum values, `usb_usual_ignore_device()`, exported device ID table. Dependencies: `usb/storage.h`. Integration role: shared quirk taxonomy consumed by usb-storage matching/probe paths and proc/debug reporting. Risks: flags are stored in `usb_device_id.driver_info`, so numeric stability matters; macro expansion style means additions affect both enum and any proc-display logic alluded to in comments. Study notes: lower 24 bits stay compatible with old usb-storage flags, but newer flags extend past that.
