# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.c`
- Purpose: populates `struct adf_hw_device_data` for the DH895xCC PF device.
- Important symbols: `get_accel_mask()`/`get_ae_mask()` decode fuses; `get_accel_cap()` derives crypto/compression capabilities from legacy fuses; `enable_vf2pf_interrupts()`/`disable_*vf2pf_interrupts()` implement PF-side VF messaging interrupt masking; `adf_init_hw_data_dh895xcc()` wires up all PF ops and Gen2 helpers.
- Dependencies: ADF Gen2 config/CSR/PF-VF helpers, admin/arbiter/heartbeat support, PCI config space, and local constants from the header.
- Integration role: this file is the per-SKU binding layer between the generic ADF/QAT core and DH895xCC-specific limits, BAR layout, firmware names, interrupt behavior, and reset/config callbacks.
- Risks: capability reporting is fuse-driven and strict; a mistake in fuse interpretation changes advertised services. The VF2PF interrupt masking logic is hardware-workaround-heavy and easy to regress.
- Study notes: `thrd_to_arb_map` is static policy data for arbiter servicing; `clock_frequency` is fixed to `ADF_DH895X_AE_FREQ`, which feeds heartbeat/timestamp timing.
