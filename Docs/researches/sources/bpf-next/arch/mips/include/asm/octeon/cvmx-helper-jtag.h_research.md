# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-jtag.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-jtag.h`
- Purpose: declarations for QLM JTAG helper utilities.
- Important symbols: `cvmx_helper_qlm_jtag_init`, `cvmx_helper_qlm_jtag_shift`, `cvmx_helper_qlm_jtag_shift_zeros`, `cvmx_helper_qlm_jtag_update`.
- Dependencies/integration: intended to support low-level serial/JTAG programming of QLM state during bring-up or tuning.
- Risks/study notes: interface is very raw (`bits`, `data`, `qlm`) and this header provides no safety constraints or model information.
