# Research: sources/bpf-next/fs/configfs/configfs_internal.h

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/configfs/configfs_internal.h`
Purpose: internal shared definitions for configfs core. Important symbols: `struct configfs_fragment` (lifetime gate with `frag_sem`/`frag_dead`), `struct configfs_dirent` (tree node with refcount, children, link count, element/type/mode/dentry/iattr/fragment), type flags (`CONFIGFS_*`), and helper accessors like `to_item()`, `to_attr()`, `configfs_get_config_item()`, `configfs_get()/put()`. Dependencies include VFS dentries/inodes plus external `config_item`/`config_group` APIs. Integration role: this header defines configfs’ in-memory namespace model and refcounting rules; study note is that `CONFIGFS_PINNED` vs `CONFIGFS_NOT_PINNED` drives lookup/readdir behavior.
