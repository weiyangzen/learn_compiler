# Research: sources/bpf-next/drivers/gpu/drm/amd/include/cgs_common.h

Source group: `group-001572-7c242f0605bc`
Grouped report: `Docs/researches/groups/group-001572-7c242f0605bc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/cgs_common.h`
- Purpose: common CGS (Common Graphics Services) interface used by AMD driver components to abstract MMIO, indirect-register access, and firmware metadata lookup.
- Important symbols/configuration: `enum cgs_ind_reg` defines indirect register spaces; `enum cgs_ucode_id` enumerates firmware classes; `struct cgs_firmware_info` is the firmware metadata payload; `struct cgs_ops` is the vtable; `struct cgs_device` is the base object. Helper macros such as `CGS_REG_SET_FIELD`, `CGS_REG_GET_FIELD`, `CGS_WREG32_FIELD`, and `CGS_CALL` provide register-field and vtable-call sugar.
- Dependencies/integration role: includes `amd_shared.h` and forward-declares `struct cgs_os_ops`. This is a thin interface boundary between hardware-specific code and the concrete OS/driver implementation that supplies the ops table.
- Risks: heavy macro use assumes generated register naming conventions (`mm##reg`, `ix##reg`, `reg__field__SHIFT`, `..._MASK`) exist and match. `CGS_CALL` blindly casts `dev` to `struct cgs_device *`, so embedding/layout assumptions are strict. `CGS_OS_CALL` references `os_ops`, but the visible base struct only exposes `ops`; that split makes the interface easy to misuse unless the concrete device type extends the base exactly as expected.
- Study notes: start from `struct cgs_ops`; it tells you the minimum services any CGS backend must provide. Then inspect which call sites use direct function pointers versus the field-access macros.
