# Research: sources/bpf-next/scripts/dtc/libfdt/fdt_addresses.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt_addresses.c`
- Purpose: helpers around `#address-cells`/`#size-cells` and address-range property construction.
- Important symbols/config: `fdt_cells()` validates a single-cell property and caps against `FDT_MAX_NCELLS`; defaults are `2` address cells and `1` size cell when not found; `fdt_appendprop_addrrange()` encodes ranges.
- Dependencies/integration: built on libfdt property APIs and endian helpers; used by callers that need to append properly encoded address/size tuples.
- Risks: implementation only supports 1- or 2-cell address/size forms in `fdt_appendprop_addrrange()`; validates overflow when 64-bit values are narrowed to 32-bit encodings.
- Study notes: `#address-cells == 0` is treated as invalid in `fdt_address_cells()`.
