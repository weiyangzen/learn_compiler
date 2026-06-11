# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_regs.h`
- Purpose: full MMIO register map for the `DCORE0_VDEC0_BRDG_CTRL` block controlling the video-decoder bridge.
- Important symbols: control/status groups for CGM/idle/graceful stop, interrupt and AXI-violation handling, decoder protection and legal AXSIZE policy, per-client VCD/L2C/NRM/ABNRM interrupt and MSI-X handling, counters, HW-event tracing, and AXI split/termination behavior.
- Dependencies/integration: central bridge-control surface for routing decoder traffic, MSI-X traffic, and fault handling; logically paired with the AXUSER client headers and `dcore0_vdec0_brdg_ctrl_masks.h`.
- Risks/study notes: the file mixes policy, telemetry, and error handling; per-client blocks repeat with regular spacing, which is useful for abstraction but easy to misuse if hardcoded individually.
