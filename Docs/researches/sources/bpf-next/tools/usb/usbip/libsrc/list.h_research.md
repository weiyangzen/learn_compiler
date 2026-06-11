# Research: sources/bpf-next/tools/usb/usbip/libsrc/list.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/list.h`
**Purpose:** stripped-down Linux-kernel-style intrusive doubly linked list for userspace code. **Important symbols:** `struct list_head`, `LIST_HEAD_INIT`, `INIT_LIST_HEAD`, `list_add`, `list_del`, `list_entry`, `list_for_each`, `list_for_each_safe`, `container_of`. **Dependencies/integration:** used by usbip exported-device lists. **Risks/study notes:** relies on GNU `typeof` statement expressions; there is no `list_empty()` helper here, and deleted entries are poisoned, so use-after-delete bugs stay possible if callers ignore invariants.
