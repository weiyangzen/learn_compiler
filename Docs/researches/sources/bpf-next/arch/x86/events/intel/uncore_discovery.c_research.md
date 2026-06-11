# Research: sources/bpf-next/arch/x86/events/intel/uncore_discovery.c

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/uncore_discovery.c`
- Purpose: parses Intel uncore PerfMon discovery tables and converts discovered units into generic `intel_uncore_type`/box topology usable by the common uncore framework.
- Important symbols/config: discovery RB trees (`discovery_tables`), `intel_uncore_discovery_type/unit` population, `uncore_discovery_{pci,msr}()`, `__parse_discovery_table()`, generic format attributes, and generic ops for MSR/PCI/MMIO discovered PMUs.
- Dependencies: discovery layout definitions from `uncore_discovery.h`, PCI/MSR accessors, RB-tree helpers, and common uncore registration code.
- Integration role: enables generic uncore support when a CPU exposes discoverable PMON units. It also supplies generic ops and `intel_uncore_generic_init_uncores()` used by the fallback/generic path.
- Risks: die assignment may fall back to discovery order when NUMA data is absent, which is functional but heuristic. Discovery parsing trusts hardware table structure and ignores unsupported/invalid units silently in several places.
- Study notes: separate two concerns: table parsing/building of RB trees, and generic PMU synthesis from those trees. `intel_generic_uncore_assign_hw_event()` is the key bridge from discovery metadata to actual counter/control register addresses.
