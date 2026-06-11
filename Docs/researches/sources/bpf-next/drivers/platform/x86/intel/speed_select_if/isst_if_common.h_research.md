# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_common.h

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_common.h`
Shared internal header defining device types, API versions, the callback registration contract `struct isst_if_cmd_cb`, and helper prototypes used by all ISST backends. Its integration role is architectural: it pins the common/frontend-backend split and the char-device IOCTL dispatch model; main risk is manual compatibility management because API versioning and callback semantics are not self-describing beyond comments.
