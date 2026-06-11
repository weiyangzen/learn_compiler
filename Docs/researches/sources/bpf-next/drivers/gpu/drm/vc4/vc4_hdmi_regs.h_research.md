# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi_regs.h

Source group: `group-001820-2809dd4a72dd`
Grouped report: `Docs/researches/groups/group-001820-2809dd4a72dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi_regs.h`
- Purpose: register namespace abstraction for all VC4/VC5/VC6 HDMI sub-blocks plus safe-ish read/write helpers.
- Important symbols/configuration:
  - `enum vc4_hdmi_regs` names register banks (`VC4_HDMI`, `VC4_HD`, `VC5_CEC`, `VC5_CSC`, `VC5_DVP`, `VC5_PHY`, `VC5_RAM`, `VC5_RM`).
  - `enum vc4_hdmi_field` is the global symbolic register ID space used throughout the driver.
  - `struct vc4_hdmi_register` maps symbolic IDs to bank + offset.
  - Static arrays `vc4_hdmi_fields`, `vc5_hdmi_hdmi{0,1}_fields`, `vc6_hdmi_hdmi{0,1}_fields` encode variant-specific register layouts.
  - `__vc4_hdmi_get_field_base()`, `vc4_hdmi_read()`, `vc4_hdmi_write()` provide the indirection layer behind `HDMI_READ` / `HDMI_WRITE`.
- Dependencies:
  - Requires `struct vc4_hdmi` and variant metadata from `vc4_hdmi.h`.
  - Uses PM-runtime state checks and KUnit hooks (`kunit_fail_current_test`) during register access.
- Integration role:
  - This is the reason most higher-level code can be variant-agnostic. The core logic talks in `HDMI_*` symbolic fields and the active variant resolves offsets/base windows.
- Risks:
  - `enum vc4_hdmi_field` ordering must stay aligned with the variant register arrays; this is an ABI-like internal contract.
  - `vc4_hdmi_write()` asserts `hw_lock`, but `vc4_hdmi_read()` does not; call sites must still enforce their own locking discipline.
  - Invalid register IDs or wrong `num_registers` silently degrade to warnings and zero reads/writes.
- Study notes:
  - Start with the register arrays for one SoC generation, then inspect how `vc4_hdmi_build_regset()` in `vc4_hdmi.c` reuses the same metadata for debugfs dumps.
