# Research: sources/bpf-next/block/partitions/ibm.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/ibm.c`
IBM DASD partition parser for `VOL1`, `LNX1`, and `CMS1` labels: `ibm_partition()` gets geometry plus optional `dasd_biodasdinfo`, `find_label()` probes label locations, and the type-specific helpers convert VTOC/CMS metadata into `put_partition()` calls after EBCDIC-to-ASCII conversion. Dependencies are DASD/VTOC headers, `check.h`, and block-geometry callbacks; risks are CHH/blocksize math (`cchh2blk()`, `cchhb2blk()`), format-specific fallback behavior for unlabeled LDL disks, and size inference when geometry and real sector count disagree; study `find_label()` and the three `find_*_partitions()` flows.
