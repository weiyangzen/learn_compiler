# Research: sources/bpf-next/fs/char_dev.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/char_dev.c`
Purpose: generic kernel character-device number registry and `cdev` lifetime/open plumbing.
Key symbols: major registry (`chrdevs`, `__register_chrdev_region`, `__unregister_chrdev_region`, `find_dynamic_major`), public region APIs, `cdev_add/del/init/alloc`, `cdev_device_add/del`, inode-to-cdev open path (`chrdev_open`), and `kobj_map` lookup.
Dependencies/integration: core VFS/kobject/module infrastructure; exports standard char-device APIs used by drivers and modules.
Risks/study notes: two-level object lifetime exists: number reservation and `cdev` kobject registration are separate. `chrdev_open` must handle races when `inode->i_cdev` is installed concurrently, and `cdev_del` only prevents new opens, not existing file ops.
