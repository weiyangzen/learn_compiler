# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_hw_autogen.h

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_hw_autogen.h`
- Purpose: machine-generated MMIO register and bitfield definitions for ICE hardware blocks.
- Important symbols: thousands of address macros covering AdminQ/mailbox rings, interrupts, reset/status, scheduler/queue state, flow director, timestamping/PTP, NVM, GPIO, power, and statistics. Some helpers branch by MAC type, e.g. `GL_MDET_TX_TCLAN_BY_MAC(hw)`.
- Dependencies: relies on common bit helpers like `BIT`, `GENMASK`, and ICE mask helpers such as `ICE_M`.
- Integration role: low-level ABI surface between driver code and the device register layout. Other ICE source files depend on these macros instead of hardcoding offsets.
- Risks: because it is generated, local manual edits are likely wrong or temporary. Any mismatch between this file and the actual hardware/firmware spec would propagate widely. There is no type safety; call sites must choose correct register family and MAC-specific variant.
- Study notes: useful to scan by subsystem prefix (`PF_FW_*`, `GLINT_*`, `GLNVM_*`, `GLTSYN_*`, etc.). The `*_BY_MAC(hw)` macros mark places where E800/E830 layouts diverge.
