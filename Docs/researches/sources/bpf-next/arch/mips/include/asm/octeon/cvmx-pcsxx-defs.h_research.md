# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pcsxx-defs.h

Source group: `group-000779-6e59a1f23710`
Grouped report: `Docs/researches/groups/group-000779-6e59a1f23710_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pcsxx-defs.h`
- Purpose: register definitions for the 10Gb/XAUI-style PCS block (`PCSXX`), with family-aware address helpers plus unions for control, status, sync, polarity, logic-analyzer, and interrupt state.
- Important symbols/configuration: `CVMX_PCSXX_*_REG(block_id)` inline helpers select per-family base/stride; unions like `cvmx_pcsxx_control1_reg`, `status1_reg`, `status2_reg`, `10gbx_status_reg`, `bit_lock_status_reg`, `tx_rx_states_reg`, and `int_reg` expose the hardware-visible state machine and link-quality bits.
- Dependencies: same platform helpers as `cvmx-pcsx-defs.h`: `cvmx_get_octeon_family()`, family constants/masks, and `CVMX_ADD_IO_SEG()`. Declares external `__cvmx_interrupt_pcsxx_int_en_reg_enable`.
- Integration role: complements `cvmx-pcsx-defs.h` for higher-speed PCS hardware. Driver code can use it for XAUI/10Gb lane sync, training, fault detection, swap/polarity control, and interrupt configuration without hardcoding per-family address strides.
- Risks: CN68XX uses a different block stride from earlier families, so hardcoded arithmetic outside these helpers would be fragile. Some unions have `cn52xx`/`cn52xxp1` specializations, indicating that even identical register names may drop or repurpose bits across revisions.
- Study notes: compared with `PCSX`, this file is more focused on lane sync/alignment and 10Gb status than autonegotiation. A good reading path is control/status first, then `10gbx_status`, `bit_lock_status`, `rx_sync_states`, and finally interrupt/polarity registers for failure handling.
