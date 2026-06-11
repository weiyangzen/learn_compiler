# Research: sources/bpf-next/include/uapi/mtd/mtd-user.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/mtd/mtd-user.h`
Thin userspace-facing wrapper that includes `mtd/mtd-abi.h` and provides legacy typedef aliases such as `mtd_info_t` and `erase_info_t`. Its purpose is compatibility and simpler inclusion, with no new ABI content of its own. Risk is mostly historical inertia: consumers may keep using older typedef names and miss newer structures defined only in `mtd-abi.h`.
