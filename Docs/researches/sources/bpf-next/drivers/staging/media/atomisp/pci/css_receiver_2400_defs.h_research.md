# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_receiver_2400_defs.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_receiver_2400_defs.h`
Hardware ABI header for the CSI-2 receiver/backend block: register indices, port offsets, field widths, IRQ bit numbers/cause strings, compression scheme packing, RAW16/18 controls, and backend streaming word layout. It depends on `css_receiver_2400_common_defs.h` for shared widths and is consumed by receiver/input-system code; study it as the canonical register map, with care around bitfield math and write semantics because these macros are ABI-critical and easy to misuse.
