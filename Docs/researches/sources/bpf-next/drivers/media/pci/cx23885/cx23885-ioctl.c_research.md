# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-ioctl.c

Source group: `group-002160-3a62a137c7c1`
Grouped report: `Docs/researches/groups/group-002160-3a62a137c7c1_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-ioctl.c`
- Purpose: advanced debug ioctl support for chip/register inspection and modification.
- Important symbols/configuration: `cx23885_g_chip_info`; under `CONFIG_VIDEO_ADV_DEBUG`, `cx23885_g_register` / `cx23885_s_register` plus cx23417-specific helpers.
- Dependencies: V4L2 debug ioctl structs, PCI BAR size checks, encoder register accessors `mc417_register_read/write`.
- Integration role: exposes bridge MMIO and optional cx23417 encoder register access through V4L2 debug ioctls.
- Risks: guarded only by config, not privilege logic here; register access is restricted to aligned offsets/ranges but still writes live hardware state.
- Study notes: `match.addr == 0` means bridge MMIO, `== 1` means cx23417 encoder space.
