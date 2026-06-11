# Research: sources/bpf-next/arch/mips/mti-malta/malta-dtshim.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/malta-dtshim.c`
- Purpose: runtime FDT patcher for Malta, mainly to synthesize `/memory` and remove/fix up the GIC description when hardware doesn’t match the DT.
- Important symbols/config: `malta_scon()` classifies the system controller; `gen_fdt_mem_array()` models `MEM_MAP_V1/V2`; `append_memory()` derives `physical_memsize` from firmware env/cmdline and writes `memory` + `linux,usable-memory`; `remove_gic()` disables or retargets interrupts if no usable GIC exists; `malta_dt_shim()` opens, edits, packs, and returns the adjusted FDT.
- Dependencies/integration: uses libfdt, firmware env/cmdline, Malta controller registers, optional CM/GIC probing, and global `physical_memsize`.
- Risks/study notes: mutable DT logic is highly platform-assumptive. The memory-map handling around the 256 MiB I/O hole and EVA mode is central to Malta boot behavior.
