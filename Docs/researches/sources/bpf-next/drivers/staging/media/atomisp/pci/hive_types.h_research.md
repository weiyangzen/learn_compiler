# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_types.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_types.h`
Fundamental HRT type system: boolean/integer typedefs, width constants, `hrt_data` as 32-bit, `hrt_address` as 64-bit, simulation address types, and many ID aliases for MMIO/streaming devices. This file underpins the entire CSS hardware abstraction. Risk is portability: it assumes specific integer widths and makes host/target address-size decisions central to ABI.
