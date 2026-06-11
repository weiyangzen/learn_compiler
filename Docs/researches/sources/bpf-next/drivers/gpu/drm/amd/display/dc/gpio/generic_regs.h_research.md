# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/generic_regs.h

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/generic_regs.h`
Shared register-description macros and types for generic GPIO mux blocks. `GENERIC_REG_LIST`, `GENERIC_MASK_SH_LIST`, `struct generic_registers`, and `struct generic_sh_mask` define a mux register plus two bitfields (`GENERIC_EN`, `GENERIC_SEL`) on top of base GPIO regs. Integration depends on callers predefining `REG` and `SF_GENERIC`; study note is that this models mux-control blocks, not every logical generic GPIO bit, which explains some later sparse-table backends.
