# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_2_offset.h

Source group: `group-001549-3efc62ff02fb`
Grouped report: `Docs/researches/groups/group-001549-3efc62ff02fb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_2_offset.h`
- Purpose: large SMUIO 13.0.2 register map defining offsets for both the main SMUIO block and the power-side SMUIO block.
- Important symbols/configuration: main block at base `0x5a000`, power block at base `0x5a800`. The main block includes full I2C0/I2C1 register banks, ROM control/data windows, GPIO pad control, pinstraps, PCC/GPIO interrupt selection, SMIO routing, and GFX misc control. The power block includes discovery/versioning, PWROK gap control, TSC increment/count/shadow registers, scratch registers, and display-timer/interrupt-handling control.
- Dependencies: meant to pair with a corresponding 13.0.2 mask header; this file only gives addresses and `BASE_IDX` values. Naming uses `reg*` rather than `mm*`.
- Integration role: this is the full address inventory a driver would need to program SMUIO features for this IP revision. The contiguous register runs make it suitable for generic register-access helpers and for keeping hardware programming tables versioned by ASIC generation.
- Risks: because many names are repeated across generations, the main risk is silent address drift when mixing this header with masks from another version. The file also mixes `BASE_IDX 0` and `BASE_IDX 1` by address block, so accessors must preserve block identity. Large contiguous ROM and GPIO regions invite off-by-one mistakes during table-driven code generation.
- Study notes: this header shows the structural correspondence to the 11.0.0 mask file very clearly: almost every register family named in that mask header appears here as an offset. It is useful as the “where” half of the SMUIO hardware description.
