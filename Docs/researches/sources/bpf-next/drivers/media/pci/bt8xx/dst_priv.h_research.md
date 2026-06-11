# Research: sources/bpf-next/drivers/media/pci/bt8xx/dst_priv.h

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_priv.h`
- Purpose: private bt878 bridge control ABI for DST support.
- Important symbols/config: `struct dst_gpio_enable`, `struct dst_gpio_output`, `struct dst_gpio_read`, `union dst_gpio_packet`; command IDs `DST_IG_ENABLE`, `DST_IG_WRITE`, `DST_IG_READ`, `DST_IG_TS`; bridge callback declaration `bt878_device_control`.
- Dependencies: relies on `struct bt878` being implemented elsewhere.
- Integration role: `dst.c` uses this miniature command protocol to toggle GPIO direction/output, read input state, and set transport packet size on the bt878 side.
- Risks: this is a thin binary/control boundary; command IDs and union layout must exactly match the bt878-side implementation. There is no type-safe separation between different packet interpretations.
- Study notes: understanding `dst_gpio_outb`/`dst_gpio_inb` in `dst.c` is easier once this header’s union packing is clear.
