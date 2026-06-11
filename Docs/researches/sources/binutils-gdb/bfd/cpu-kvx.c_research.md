# Research: sources/binutils-gdb/bfd/cpu-kvx.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-kvx.c`
Purpose: defines KVX variants and custom compatibility across `usr` and `64` forms. Important symbols: `kvx_compatible`, `scan`, and the chain from `bfd_kvx_arch` through `kv3-2`, `kv4-1`, and `:64`/`:usr` variants. Dependencies/integration: custom scan only recognizes exact printable names or the default `"kvx"`. Risks/study notes: compatibility is intentionally narrow; only specific `kv3_1_64`/`kv3_1_usr` and `kv3_2_64`/`kv3_2_usr` pairings collapse, everything else avoids silent transmutation.
