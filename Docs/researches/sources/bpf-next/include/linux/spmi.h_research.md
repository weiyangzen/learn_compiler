# Research: sources/bpf-next/include/linux/spmi.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/spmi.h`
- Purpose / key symbols / deps: kernel bus API for SPMI. Defines bus command opcodes, `spmi_device`, `spmi_controller`, `spmi_driver`, registration helpers, managed allocation helpers, and convenience register/command prototypes. Depends on the driver core, OF/devicetable support, and device-managed resource conventions.
- Integration / risks / study notes: controller drivers implement `cmd/read_cmd/write_cmd`; slave drivers bind through `spmi_driver`. Risks are bus-address width differences (`u8` vs `u16` accesses), reference counting through embedded `struct device`, and runtime-PM semantics described in comments rather than enforced by type system.
