# Research: sources/bpf-next/include/linux/mfd/da8xx-cfgchip.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/da8xx-cfgchip.h`
- Purpose: syscon-style bitfield definitions for TI DA8xx `CHIPCFGx` registers used by multiple consumers.
- Important symbols: `CFGCHIP(n)` register-offset macro and large groups of mux/clock/USB/EMAC selection bits for `CFGCHIP0` through `CFGCHIP4`.
- Dependencies/integration: depends only on bitops; intended for unrelated drivers to share one authoritative source for system-configuration register encodings instead of open-coding shifts and masks.
- Risks: these are SoC-global mux settings, so writes are high impact and cross-subsystem. The header has a visible copy/paste oddity where `CFGCHIP0_EDMA31TC0DBS*` macros appear in the `CFGCHIP1` block; not necessarily wrong, but it hurts readability and raises suspicion about grouping quality.
- Study notes: this is not an MFD child API so much as a shared syscon vocabulary. Group definitions by functional block: eCAP sources, USB PHY, EMAC/uPP/PLL1, and McASP mute.
