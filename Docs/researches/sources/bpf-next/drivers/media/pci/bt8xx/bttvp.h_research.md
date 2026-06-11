# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttvp.h

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttvp.h`
- Purpose: private internal header tying the whole bttv subsystem together.
- Important symbols/config: format/resource constants, `struct bttv_tvnorm`, `struct bttv_format`, `struct bttv_ir`, `struct bttv_geometry`, `struct bttv_buffer`, `struct bttv_vbi_fmt`, `struct bttv_crop`, `struct bttv`, MMIO helper macros `btwrite`/`btread`/`btand`/`btor`/`btaor`.
- Dependencies: pulls in most kernel/media headers plus `bt848.h`, `btcx-risc.h`, and public `bttv.h`.
- Integration role: shared state contract among all bttv implementation files. Queue state, IRQ state, crop/VBI arbitration state, subdevice pointers, DMA memory, IR, and controls all live here.
- Risks: `struct bttv` is very large and has mixed locking domains (`lock`, `s_lock`, `gpio_lock`) documented only by comments. Misunderstanding which fields are protected by which lock is a likely maintenance hazard.
- Study notes: this header is the roadmap. The comments around `crop`, `vbi_end`, `crop_start`, and RISC state are especially useful before reading queue/IRQ code.
