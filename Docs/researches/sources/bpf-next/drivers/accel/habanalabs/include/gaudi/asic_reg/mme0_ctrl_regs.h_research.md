# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_ctrl_regs.h

Source group: `group-000991-df6af50af6d6`
Grouped report: `Docs/researches/groups/group-000991-df6af50af6d6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_ctrl_regs.h`
Purpose: auto-generated register address map for the `MME0_CTRL` block, exposing MMIO offsets for descriptor programming, execution control, status, interrupts, and shadow descriptor banks.

Important symbols/configuration:
- `ARCH_*` region (`0x60000+`) describes the active descriptor layout:
  - base addresses for S/L/O tensors
  - tensor valid elements, loop strides, ROI sizes, spatial strides/sizes
  - AGU local/remote ROI base and start offsets
  - sync object, perf event, padding, metadata, rate-limiter fields
- Runtime control/status:
  - `mmMME0_CTRL_CMD`, `STATUS1`, `RESET`, `QM_STALL`, `INTR_CAUSE`, `INTR_MASK`, `PROT`
  - PCU/rate-limiter controls and debug counters
- Four shadow banks (`SHADOW_0` .. `SHADOW_3`) duplicate the descriptor register layout at later offsets, likely for staged/preloaded work descriptors.

Dependencies:
- Standalone macro header; consumed by higher-level Gaudi driver code and by aggregate headers like `gaudi_regs.h`.

Integration role:
- Defines the software-visible ABI for programming MME0 workloads via MMIO.
- Shadow banks imply command buffering or descriptor preloading support around the MME execution pipeline.

Risks:
- Pure offsets only: field meanings, units, and valid combinations are not encoded here.
- Very large duplicated surface area increases the chance of using the wrong tensor/AGU/shadow register.
- Auto-generated warning means manual edits are unsafe and will be overwritten.

Study notes:
- The naming scheme is the main guide: `TENSOR_{S,L,O}`, `AGU_{S,L,O}_{LOCAL,REMOTE}`, then descriptor-global control.
- The shadow-bank replication is the dominant structural feature; learn one bank, then map the same pattern across `SHADOW_0..3`.
