# Research: sources/bpf-next/drivers/gpib/common/ibsys.h

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/common/ibsys.h`
- Purpose: shared internal header for the common core.
- Important symbols: address bounds `MAX_GPIB_PRIMARY_ADDRESS` and `MAX_GPIB_SECONDARY_ADDRESS`; prototypes for board allocation/deallocation, status queue helpers, serial poll helpers, and `autopoll_all_devices()`.
- Dependencies: includes `gpibP.h` plus Linux kernel/timer/I/O headers; serves as the bridge header used by both `gpib_os.c` and `iblib.c`.
- Integration role: exposes only a small internal API surface, suggesting most shared state is expected through `struct gpib_board` and related types from `gpibP.h`.
- Study notes: this header is intentionally narrow; deeper type definitions and ABI structs must live in `gpibP.h`, which is not included in the prompt.
