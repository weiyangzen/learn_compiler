# Research: sources/bpf-next/include/linux/if_fddi.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_fddi.h`
- Purpose: defines the kernel FDDI statistics structure, combining generic netdevice stats with RFC 1512-style SMT/MAC/path/port counters and state.
- Important symbols: `struct fddi_statistics` with `gen` plus dozens of FDDI-specific management and error fields.
- Dependencies/integration: depends on `net_device_stats` and FDDI UAPI constants like `FDDI_K_ALEN`.
- Risks: large structure with protocol-specific semantics; any consumer must match RFC meanings rather than assume generic packet counters.
- Study notes: effectively a layout contract for FDDI drivers exporting legacy statistics.
