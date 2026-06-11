# Research: sources/bpf-next/drivers/rpmsg/rpmsg_char.h

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/rpmsg_char.h`
- Purpose: small internal header abstracting endpoint char-device helpers behind `CONFIG_RPMSG_CHAR`.
- Important symbols: `rpmsg_chrdev_eptdev_create()` and `rpmsg_chrdev_eptdev_destroy()`, plus `-ENXIO` inline stubs when the feature is disabled.
- Dependencies/integration: used by `rpmsg_ctrl.c` and any transport/control code that wants to instantiate or tear down endpoint devices without direct knowledge of the char-driver implementation.
- Risks: callers must handle `-ENXIO` at runtime when `CONFIG_RPMSG_CHAR` is off.
- Study notes: pure build-time interface boundary; no state or ABI here.
