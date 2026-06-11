# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_global_conf_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_global_conf_regs.h`
Auto-generated register offset map for the broad `PSOC_GLOBAL_CONF` block. This is effectively the address companion to the masks header, with major areas for non-reset/cold-reset flop windows, boot and PCIe/PRSTN controls, scratchpads and semaphores (32 each), CPU/KMD communication/status, interrupt/status aggregation, memory repair, reset configuration/state, large pad-configuration tables (`PAD_1V8_CFG_*`, `PAD_3V3_CFG_*`, `PAD_DEFAULT_*`, `PAD_SEL_*`), ADC settings, and per-unit reset-control registers (`RST_CTRL_*`). Dependencies are the field masks in `psoc_global_conf_masks.h` and generic MMIO access code. Integration role is as one of the main PSOC control-plane register maps for bring-up, reset orchestration, pad muxing, and diagnostics. Risks/study notes: the file is huge and index-heavy, so off-by-one selection bugs are a real concern; several logical values are split low/high across consecutive registers, and array-style register families should be treated programmatically rather than manually.
