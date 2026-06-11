# Research: sources/bpf-next/arch/arm/mach-socfpga/self-refresh.S

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/self-refresh.S`
Assembly routine executed from OCRAM to enter/exit SDRAM self-refresh around `wfi`, returning loop counts in low/high 16-bit halves for entry/exit polling. It is tightly hardware-specific and assumes prior bootloader configuration of SDR controller low-power fields; the main study focus is the handshake on `LOWPWREQ`/`LOWPWRACK`.
