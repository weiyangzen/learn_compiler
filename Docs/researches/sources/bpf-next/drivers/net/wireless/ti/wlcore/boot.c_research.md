# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/boot.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/boot.c`
Implements shared firmware boot flow: upload chunked firmware images, upload NVS tables, run firmware, parse/validate firmware version, read static data, and establish mailbox addresses and partitions. `wlcore_boot_upload_firmware()` interprets the on-wire blob as big-endian `(chunks, addr, len, data...)`; `wlcore_boot_upload_nvs()` patches the MAC address into the NVS image and writes burst/register plus table sections; `wlcore_boot_run_firmware()` halts/releases the CPU, waits for `WL1271_ACX_INTR_INIT_COMPLETE`, reads mailbox pointers, validates firmware version, unmasks events, and switches to work partition. Dependencies include common register access, partitions, event unmasking, lower-driver min-version tables, and external firmware/NVS blobs. Risks/study notes: this code is extremely format-sensitive; malformed firmware/NVS inputs return hard errors; version validation compares multiple fields with wildcard support and gates driver/fw compatibility.
