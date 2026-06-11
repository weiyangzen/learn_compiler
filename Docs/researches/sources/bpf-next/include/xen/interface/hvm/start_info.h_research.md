# Research: sources/bpf-next/include/xen/interface/hvm/start_info.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/hvm/start_info.h`
Purpose: boot-time start-info structure for PVH guests and HVM guests entered with `%ebx` pointing at the block. Important symbols are `XEN_HVM_START_MAGIC_VALUE`, `XEN_HVM_MEMMAP_TYPE_*`, `struct hvm_start_info`, `struct hvm_modlist_entry`, and `struct hvm_memmap_table_entry`; integration role is conveying modules, cmdline, ACPI RSDP, and optional memory map via guest-physical addresses. Risks/study notes: versioned trailing fields require compatibility checks, `0` in address fields means “not present,” and the layout description above the C structs is the canonical ABI description.
