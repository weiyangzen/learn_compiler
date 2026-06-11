# Research: sources/bpf-next/drivers/firmware/arm_scmi/pinctrl.c

Source group: `group-001289-2a5b3f2a34fd`
Grouped report: `Docs/researches/groups/group-001289-2a5b3f2a34fd_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/pinctrl.c`
- Purpose: SCMI Pinctrl protocol implementation, exposing pin/group/function enumeration, muxing, pin/group settings reads and writes, and request/release operations.
- Important symbols/configuration: `struct scmi_pinctrl_info` owns lazy caches for pins/groups/functions. Several bitfield macros decode protocol responses (`GET_GROUPS_NR`, `EXT_NAME_FLAG`, `RETURNED`, `REMAINING`, config masks). Supported version is `0x10000`.
- Dependencies: SCMI iterator helpers from the core are used heavily for multipart `LIST_ASSOCIATIONS` and `SETTINGS_GET`; depends on `protocols.h` for exported ops and `common.h` for transfer helpers.
- Integration role: provides `scmi_pinctrl_proto_ops` to higher layers for counting objects, resolving names, reading group/function associations, setting mux, reading/writing config values, and pin request/free. Initialization only fetches top-level counts; detailed objects are fetched lazily on first access.
- Risks: lazy cache population for groups/functions/pins is not synchronized, so concurrent first access could race allocations and `present` flags; `settings_conf` chunks writes based on transport max message size, so size/accounting bugs would fragment configuration incorrectly; function selectors are not valid for all commands and several helpers reject misuse explicitly.
- Study notes: the iterator pattern is the main design motif here. Read `scmi_pinctrl_settings_get()` and `scmi_pinctrl_list_associations()` as examples of how the generic multipart helper from `driver.c` is intended to be reused.
