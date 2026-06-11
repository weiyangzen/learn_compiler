# Research: sources/bpf-next/drivers/soc/renesas/r9a08g046-sysc.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/r9a08g046-sysc.c`
Purpose: RZ/G3L variant of the RZ system-controller metadata and regmap access policy.

Important symbols/configuration: Similar whitelist structure to G3S, but register set includes `SYS_PWRRDY_N` and `SYS_IPCONT_SEL_CLONECH`. `rzg3l_sysc_soc_id_init_data` expects ID `0x87d9447`.

Dependencies/integration: Consumed by `rz-sysc.c` via `rzg3l_sysc_init_data`.

Risks/study notes: Copyright year is 2026, which stands out relative to neighboring files but is not semantically relevant. Max register is `0xe2c`, so later offsets are blocked by regmap.
