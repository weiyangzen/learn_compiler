# Research: sources/bpf-next/drivers/md/dm-vdo/Kconfig

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/Kconfig`
Purpose: Kconfig entry for the VDO DM target.

Important symbols/configuration:
- `config DM_VDO` is a tristate named “VDO: deduplication and compression target”.
- Hard dependency on `64BIT` and `BLK_DEV_DM`.
- Selects `DM_BUFIO`, `LZ4_COMPRESS`, `LZ4_DECOMPRESS`, and `MIN_HEAP`.

Dependencies:
- Build-time only; defines whether `dm-vdo` objects from the adjacent `Makefile` are compiled.

Integration role:
- Exposes the feature to kernel config and ensures prerequisite subsystems/libraries are enabled.
- Help text states the module name is `dm-vdo`.

Risks:
- 64-bit-only constraint is explicit; no fallback exists for 32-bit builds in this subset.
- `select` pulls in compression and heap helpers transitively, so config changes affect other subsystems’ build graph.

Study notes:
- Useful as the top-level entry point for understanding why the VDO code exists and what capabilities it claims in-tree.
