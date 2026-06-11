# Research: sources/bpf-next/drivers/misc/mei/bus-fixup.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/bus-fixup.c`
- Purpose: policy/fixup layer run during MEI client-bus enumeration to blacklist, whitelist, rename, or preinitialize specific firmware clients.
- Important symbols/config: fixup hooks `number_of_connections`, `blacklist`, `whitelist`, `mei_mkhi_fix`, `mei_gsc_mkhi_ver`, `mei_gsc_mkhi_fix_ver`, `mei_wd`, `mei_nfc`, `vt_support`, `pxp_is_ready`; `mei_fixups[]` ordered dispatch table.
- Dependencies: MEI bus/core APIs, MKHI protocol structs, NFC private command formats, optional PCI ME transport for watchdog protocol-version quirks.
- Integration role: called from `mei_cl_bus_dev_setup()` before device add; determines whether a firmware client becomes a Linux bus device and may populate bus-level state like firmware version or OS version.
- Risks: ordering matters because `MEI_UUID_ANY` hooks run both before and after specific hooks; some hooks open temporary MEI connections during enumeration, so failures can suppress device matching.
- Study notes: NFC fixup connects to a separate INFO GUID, queries radio identity, and rewrites `cldev->name` so the correct downstream driver can match.
