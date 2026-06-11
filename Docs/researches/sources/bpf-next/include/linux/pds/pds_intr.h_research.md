# Research: sources/bpf-next/include/linux/pds/pds_intr.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pds/pds_intr.h`
- Defines the interrupt control/status register format and MMIO helpers for PDS interrupt resources.
- Important symbols are `struct pds_core_intr`, the control bits `PDS_CORE_INTR_F_UNMASK` and `PDS_CORE_INTR_F_TIMER_RESET`, the credit-encoding enum `pds_core_intr_credits_bits`, and the inline helpers for coalescing, masking, cleaning, and rearming interrupts.
- Dependencies are MMIO accessors (`ioread32`, `iowrite32`), warning macros, and the device identity values from core init that explain coalescing-unit conversion.
- Integration role: queue/event initialization code uses these helpers to program per-interrupt registers in BAR space and to acknowledge/rearm interrupt delivery after completions.
- Risks and study notes: the comments explicitly call `credits` a signed register; that makes the `cred` write path easy to misuse. Coalescing values are device-unit based, not microseconds directly. The helper behavior assumes exact register semantics, so bypassing them would be risky.
