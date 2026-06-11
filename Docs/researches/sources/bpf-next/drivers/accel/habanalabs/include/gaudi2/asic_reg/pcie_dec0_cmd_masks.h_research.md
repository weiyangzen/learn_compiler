# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_masks.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_masks.h`
Purpose: field-mask header for the PCIe-side decoder command block (`VSI_CMD`), describing software-visible `SWREG*` layout.

Important symbols/configuration: version/build metadata in `SWREG0/1`; interrupt source/gating in `SWREG2/25`; execution counters/address/length in `SWREG3-5` and `20-22`; AXI traffic counters in `SWREG6-14`; detailed bus handshake/work-state bits in `SWREG15`; trigger/reset/clock-gating/abort control in `SWREG16`; IRQ cause/enable in `SWREG17/18`; timeout configuration in `SWREG19`; AXI IDs, burst length, and command swap in `SWREG23`; dummy registers in `SWREG64-67`.

Dependencies: pairs directly with `pcie_dec0_cmd_regs.h`, which supplies raw addresses.

Integration role: allows driver code to program and decode a command-execution micro-engine reachable from PCIe, including start/reset, buffer execution address, IRQ policy, and runtime counters.

Risks: many control bits have low-level engine semantics; combining reset/abort/clock-gate bits incorrectly could wedge the engine. The handshake-state exposure in `SWREG15` is diagnostic but easy to misread without protocol context.

Study notes: this file is more valuable than the raw-address file for understanding behavior. The `SWREG16-23` cluster looks like the operational programming interface; the lower-numbered stats help with telemetry and debugging.
