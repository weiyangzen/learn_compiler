# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/regs.h

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/regs.h`
- Purpose: central CSR register-offset header for `e1000e`, including general MAC registers, queue register families, stats registers, timestamping registers, and a few PHY-related CSR aliases.
- Important symbols: base control/status registers (`E1000_CTRL`, `E1000_STATUS`, `E1000_MDIC`, `E1000_MANC`), queue macros (`E1000_RDBAL`, `E1000_TDBAL`, etc.), PTP registers (`E1000_SYSTIML/H`, `E1000_TIMINCA`, `E1000_SYSSTMP*`, `E1000_PLTSTMP*`), and `E1000_KMRNCTRLSTA`.
- Dependencies: consumed by low-level access macros and by functional modules such as PHY, Tx/Rx queue management, stats, and PTP code.
- Integration role: provides the numeric ABI between driver code and device MMIO layout; macroized queue register addressing hides layout differences between early and later queue indices.
- Risks: many offsets are reused under different feature names (`E1000_FEXT` and `E1000_FCAH`, etc.); correctness depends on using the name that matches the active hardware function, not just the raw address.
- Study notes: for this subset, the most immediately relevant constants are `E1000_MDIC`, `E1000_MANC`, `E1000_KMRNCTRLSTA`, `E1000_PHY_CTRL`, and the PTP register block.
