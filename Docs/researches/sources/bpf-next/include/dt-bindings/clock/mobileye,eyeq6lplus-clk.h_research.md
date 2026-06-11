# Research: sources/bpf-next/include/dt-bindings/clock/mobileye,eyeq6lplus-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mobileye,eyeq6lplus-clk.h`
Purpose: EyeQ6L Plus clock IDs for CPU, DDR, peripheral, VDI, and accelerator-related clocks. Important symbols progress from PLL roots (`EQ6LPC_PLL_*`) to domain outputs (`EQ6LPC_CPU_OCC`, `EQ6LPC_PER_*`, `EQ6LPC_VDI_OCC`).
Dependencies/integration: likely used by a single EyeQ6L+ controller exposing both PLL roots and downstream derived clocks. Risks/study notes: naming makes hierarchy explicit; consumers should not assume all IDs are independently gateable.
