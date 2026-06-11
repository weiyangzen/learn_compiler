# Research: sources/bpf-next/drivers/s390/block/dasd_int.h

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_int.h`
- Purpose: central private header for the DASD stack; defines driver state machine, core structs, inline helpers, callback ABI, flags, and exported internal APIs.
- Important symbols/config: `struct dasd_ccw_req`, `struct dasd_discipline`, `struct dasd_device`, `struct dasd_block`; state constants `DASD_STATE_*`; request status/flag bits; path-state helpers; chunk allocator helpers; debug macros `DBF_*`.
- Dependencies/integration: spans block layer, ccw I/O, s390 debug, ERP, ioctl/proc/gendisk/devmap subsystems; discipline callbacks are the main polymorphic interface between common DASD logic and device-format-specific code.
- Risks/study notes: this header is effectively an internal ABI, so callback/flag mismatches can break the whole driver; chunk management and path helpers are manual and pointer-sensitive; many inlines assume valid device/path pointers and exactly 8 channel paths.
