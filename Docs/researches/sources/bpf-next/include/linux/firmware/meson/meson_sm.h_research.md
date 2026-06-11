# Research: sources/bpf-next/include/linux/firmware/meson/meson_sm.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/meson/meson_sm.h`
- Purpose: Amlogic Meson secure-monitor firmware call interface.
- Important symbols: secure command indices (`SM_EFUSE_READ`, `SM_GET_CHIP_ID`, etc.), `meson_sm_call()`, buffer write/read variants, and `meson_sm_get()`.
- Dependencies/integration: secure firmware interaction is abstracted behind a `struct meson_sm_firmware *` retrieved from a device-tree firmware node.
- Risks/study notes: three call forms suggest scalar-only, write-buffer, and read-buffer protocols. As with other firmware RPC headers, the numeric command indices are ABI-critical and the actual transport/ownership rules live in the implementation.
