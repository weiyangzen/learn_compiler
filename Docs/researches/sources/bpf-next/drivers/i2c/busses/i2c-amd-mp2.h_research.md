# Research: sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2.h

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2.h`
Purpose: shared ABI-like header between the AMD MP2 PCI transport and platform adapter halves. It defines mailbox register offsets, command/event bit layouts, enums, shared context structs, and exported helper prototypes.

Important symbols: `union i2c_cmd_base`, `union i2c_event`, `struct amd_i2c_common`, `struct amd_mp2_dev`, speed/command/status enums, and inline runtime-PM helpers. Integration role: this is the contract layer for the split-driver design; mismatches here would break both sides. Risks/study notes: command/event layouts are bitfield-based, so compiler/ABI assumptions matter; `i2c_none` is `-1` and stored in an enum-typed field, which is valid C but worth noting when tracing state.
