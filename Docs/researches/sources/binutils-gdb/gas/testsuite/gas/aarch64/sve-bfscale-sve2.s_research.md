# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-sve2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-sve2.s`
Positive SVE2 BF16 `bfscale` test with many valid `movprfx` combinations. It exercises predicated BF16 scaling across edge `z`/`p` registers and checks both unpredicated and predicated prefixes that preserve legality. Study note: compared with the SME2 file, this one stays in scalar-vector SVE2 space and focuses more on prefix interaction than tuple geometry.
