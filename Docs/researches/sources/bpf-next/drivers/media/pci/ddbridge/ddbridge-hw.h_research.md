# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-hw.h

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-hw.h`
- Purpose: declarations for hardware-ID matching.
- Important symbols: `DDVID` vendor constant, `struct ddb_device_id`, `get_ddb_info()`.
- Integration: shared between `ddbridge-main.c` and `ddbridge-hw.c`.
- Study note: small header, but it anchors the vendor/subdevice matching contract for the whole driver family.
