# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/tgl.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/tgl.c`
Purpose: Tiger Lake platform description and ACPI DSM-based acquisition of low-power mode requirement tables.

Important symbols/configuration:
- `tgl_reg_map` and `tgl_h_reg_map`: LP vs H variants; H adds PSON residency support.
- `pmc_core_get_tgl_lpm_reqs()`: evaluates ACPI DSM UUID `57a6512e-3979-4e9d-9708-ff13b2508972`, function `1`, to fetch LPM requirement buffers.
- `tgl_core_init()`: runs generic init then ACPI DSM requirement fetch.
- Exported `tgl_signal_status_map[]`: reused by later platforms.

Dependencies:
- Reuses Cannon Lake PFEAR/LTR tables.
- Depends on ACPI DSM plumbing instead of PMT telemetry for substate requirements.

Integration role:
- Bridge generation between CNP-style MMIO-only platforms and later PMT-telemetry-driven ones.
- Selected for Tiger Lake, Rocket Lake, Alder Lake-L, and some Raptor Lake aliases in `core.c`.

Risks:
- `devm_kcalloc(&pdev->dev, lpm_size, sizeof(u32), GFP_KERNEL)` appears oversized because `lpm_size` is already byte-sized; memory waste is likely harmless but suggests unit confusion.
- If ACPI DSM returns an unexpected size or is absent, the platform still initializes but loses requirement-display support.

Study notes:
- This is the only visible path here where substate requirements come from ACPI rather than PMT telemetry.
- Comparing `tgl_core_init()` with `mtl_core_init()` shows the platform evolution clearly.
