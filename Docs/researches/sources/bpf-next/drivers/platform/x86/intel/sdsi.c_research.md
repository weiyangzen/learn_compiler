# Research: sources/bpf-next/drivers/platform/x86/intel/sdsi.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/sdsi.c`
Implements Intel On Demand/SDSi mailbox access over Intel VSEC discovery, exposes binary sysfs files for `registers`, certificates, and provisioning, and handles GUID-versioned layout differences (`SDSI_GUID_V1/V2`). Key logic lives in `sdsi_map_mbox_registers()`, mailbox acquire/poll/read/write helpers, and visibility gating via `sdsi_battr_is_visible()` using feature bits read from device registers; integration role is privileged in-band provisioning/control. Risks/study notes: protocol handling is careful about packet sizing and ownership, but functionality heavily depends on firmware semantics; `struct sdsi_priv` contains unused/typo’d fields, and access-type/layout assumptions are encoded locally rather than abstracted.
