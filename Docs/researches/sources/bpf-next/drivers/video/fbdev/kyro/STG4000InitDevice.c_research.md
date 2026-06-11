# Research: sources/bpf-next/drivers/video/fbdev/kyro/STG4000InitDevice.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000InitDevice.c`
- Purpose: low-level STG4000 core initialization, especially SDRAM setup and PLL programming.
- Important symbols: fixed SDRAM constants; `InitSDRAMRegisters()` chooses SDRAM timing from subsystem ID and chip revision; `ProgramClock()` searches PLL `F/R/OD` values under VCO constraints; `SetCoreClockPLL()` resets blocks and pushes PLL config through PCI config space.
- Dependencies: STG register access macros from `STG4000Reg.h`, PCI config access, and exported clock helpers declared in `STG4000Interface.h`.
- Integration role: called during Kyro probe/remove to stabilize core clocks and memory timings before/after mode setup.
- Risks/study notes: heavy reliance on encoded subsystem-ID bits for memory type/speed. `OS_DELAY()` is a pure busy loop. The PLL search is integer/fixed-point and optimized for “good enough” scoring rather than exhaustive minimization.
