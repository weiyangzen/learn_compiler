# Research: sources/bpf-next/fs/jfs/jfs_xtree.h

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/jfs/jfs_xtree.h`
Purpose: on-disk/in-memory xtree layout and xtree public API.

Important symbols/configuration: `xad_t` is the 16-byte extent descriptor; `XADoffset/XADaddress/XADlength` and `offsetXAD/addressXAD/lengthXAD` encode/decode fields; `MAXXLEN` bounds a single extent; slot constants `XTROOTINITSLOT_DIR`, `XTROOTINITSLOT`, `XTROOTMAXSLOT`, `XTPAGEMAXSLOT`, `XTENTRYSTART`; xtree flags `XAD_NEW`, `XAD_EXTENDED`, `XAD_COMPRESSED`, `XAD_NOTRECORDED`, `XAD_COW`. `xtheader`, `xtroot_t`, and `xtpage_t` define page/root ABI.

Dependencies/integration: includes `jfs_btree.h`; `xad_t` embeds `pxd_t`, so xtree addressing is layered on block extent descriptors. Exported APIs are the mutators/lookup/truncate helpers used by other JFS code.

Risks: this header is ABI-sensitive. The field packing, slot counts, and endian conversion macros are effectively on-disk format definitions; changes would be format-breaking.

Study notes: understand `xad_t` first; most of `jfs_xtree.c` is manipulating these macros rather than plain struct fields.
