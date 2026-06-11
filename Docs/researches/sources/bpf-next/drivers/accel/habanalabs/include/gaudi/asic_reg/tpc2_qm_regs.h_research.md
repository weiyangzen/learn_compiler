# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc2_qm_regs.h

Source group: `group-000998-c9d6daccd300`
Grouped report: `Docs/researches/groups/group-000998-c9d6daccd300_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc2_qm_regs.h`
- Purpose: auto-generated register definitions for the `TPC2_QM` queue manager, exposing the same queue/control programming surface as `TPC1_QM` for TPC instance 2.
- Important symbols/configuration: identical subsystem groups to TPC1 QM: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, `ARB_*`, `CGM_*`, rate-limit controls, indirect APB gateway, and global error capture registers.
- Dependencies: consumed by downstream MMIO code; no local abstractions, enums, or field masks are present here.
- Integration role: binds queue submission, completion handling, command processing, arbitration, and error/status reporting to the second TPC’s queue manager instance.
- Risks: same operational risks as TPC1 QM, plus potential instance confusion because symbol names differ only by `TPC1` vs `TPC2`; any tooling or scripts that generate these files must maintain exact bank counts and offsets to avoid driver/hardware ABI drift.
- Study notes: the file appears byte-for-byte structurally aligned with `tpc1_qm_regs.h` except for the base address block (`0xE88000` region). That regularity is useful when tracing per-instance register programming logic.
