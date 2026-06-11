# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/Makefile

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/Makefile`
- Purpose: builds three INT3472 module groups.
- Important symbols: `intel_skl_int3472_discrete`, `intel_skl_int3472_tps68470`, and `intel_skl_int3472_common`.
- Integration role: splits common helpers from discrete and TPS68470-specific probe paths.
- Risks/study notes: consumers need the common namespace exports available for the other two modules.
