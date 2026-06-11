# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-vbi.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-vbi.h`
- Purpose: VBI subsystem declarations.
- Important symbols: user-write helper, buffer processor, work handler, CC disable helper.
- Dependencies: `struct ivtv`, `struct ivtv_buffer`.
- Integration role: interface shared by ioctl, IRQ, and stream code.
- Risks: header declares `ivtv_used_line` and `ivtv_set_vbi`, but those implementations are not visible in the provided subset.
- Study notes: this header confirms VBI processing is split across interrupt-time buffer parsing and deferred output updates.
