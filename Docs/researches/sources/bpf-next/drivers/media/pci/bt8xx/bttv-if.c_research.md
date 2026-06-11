# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-if.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-if.c`
- Purpose: legacy exported GPIO interface for external kernel modules.
- Important symbols/config: exported symbols `bttv_get_pcidev`, `bttv_gpio_enable`, `bttv_read_gpio`, `bttv_write_gpio`; uses global `bttv_num`/`bttvs[]`.
- Dependencies: wraps the newer GPIO helpers/macros from `bttvp.h`.
- Integration role: compatibility shim for older out-of-tree or older in-tree helpers that expect card-indexed GPIO access instead of the sub-bus API.
- Risks: card indexing is global and mutable across probe/remove; callers can hit `-ENODEV` during teardown. Interface is intentionally marked obsolete and lacks richer synchronization/context tracking.
- Study notes: when reading current behavior, prefer tracing the underlying `gpio_inout`, `gpio_read`, and `gpio_bits` implementations in `bttv-gpio.c`.
