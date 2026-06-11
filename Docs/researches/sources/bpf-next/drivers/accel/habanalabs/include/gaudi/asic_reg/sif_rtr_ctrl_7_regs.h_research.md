# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_7_regs.h

Source group: `group-000996-a0fece11c2de`
Grouped report: `Docs/researches/groups/group-000996-a0fece11c2de_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_7_regs.h`
This header defines the register addresses for `SIF_RTR_CTRL_7`, the fourth visible member of the same repeated router-control family. Like the others, it is auto-generated, guarded, and contains only preprocessor constants.

The register families are unchanged from instances 4 to 6: permission selection; HBM/SRAM polynomial tables; scrambler controls; `RL_*` controls; `E2E_*` enables, sizes, set/wrap/count registers; non-linear mapping selectors and offsets; `RANGE_SEC_*` / `RANGE_PRIV_*` tables for `AW` and `AR`; hit indicators; and `RGL_*` tuning/monitoring registers. The strongest structural takeaway is the scale of the policy/configuration surface: long range-table arrays and multiple counter banks imply this block is programmed through bulk table initialization rather than a few isolated knobs.

Its integration role is to let the driver address SIF router-control instance 7 specifically; the base region starts at `0x376108`, continuing the same `0x100000` stride from prior instances. Source-level dependencies are trivial, but binary compatibility depends on this file matching the real ASIC register map exactly. Risks include confusing identical symbol families across instance headers and misunderstanding channel-specific versus global registers when reading downstream code. Study note: when reverse-mapping driver behavior, first identify the prefix family (`RANGE_`, `NL_`, `E2E_`, `RGL_`) before worrying about instance number.
