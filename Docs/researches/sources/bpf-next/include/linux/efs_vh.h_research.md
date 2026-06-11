# Research: sources/bpf-next/include/linux/efs_vh.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/efs_vh.h`
On-disk SGI EFS volume-header layout definitions. It exposes constants like `VHMAGIC`, partition counts, SGI partition type codes, and packed big-endian structures `volume_directory`, `partition_table`, and `volume_header`. Dependencies are minimal; the important detail is endian correctness via `__be16/__be32`. Integration is filesystem/parser tooling that must interpret sector-0 style volume metadata before mounting or scanning EFS media. Risk is entirely binary-layout related: wrong packing/endian handling will misread partition tables or checksums.
