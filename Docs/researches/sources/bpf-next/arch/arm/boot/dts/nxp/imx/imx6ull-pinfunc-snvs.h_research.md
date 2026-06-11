# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ull-pinfunc-snvs.h

Source group: `group-000689-da187e094979`
Grouped report: `Docs/researches/groups/group-000689-da187e094979_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ull-pinfunc-snvs.h`
Purpose: small SNVS-domain pin table for i.MX6ULL low-power/secure pads. It covers only boot mode pads and `SNVS_TAMPER0..9`.

Important symbols/configuration: macros use the same 5-field tuple layout as i.MX6UL, but every visible entry maps only to `GPIO5_IOxx`. Offsets are local to this SNVS block and use uppercase hex formatting consistently.

Dependencies: self-contained header with `__DTS_IMX6ULL_PINFUNC_SNVS_H` guard. It complements, rather than includes, the main i.MX6ULL pinfunc header.

Integration role: supplies pin constants for the always-on/SNVS pad bank, which is typically handled separately from the main IOMUXC pad space.

Risks: minimal surface area, but these pads are often security, wakeup, or boot-related, so a wrong tuple can have outsized impact. There are no alternate-function variants visible here, so any missing SNVS mux choices would have to live elsewhere.

Study notes: treat this as a separate namespace from the main pad header. The offset pattern is compact and sequential, which makes it a good reference for understanding SNVS-only pad encoding.
