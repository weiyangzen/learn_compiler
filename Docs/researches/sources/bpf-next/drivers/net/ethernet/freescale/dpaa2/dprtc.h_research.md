# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dprtc.h

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dprtc.h`
- Purpose: public DPRTC control API declaration for the DPAA2 driver stack.
- Important symbols: `DPRTC_MAX_IRQ_NUM`, `DPRTC_IRQ_INDEX`, event bits `DPRTC_EVENT_PPS/ETS1/ETS2`, and function prototypes matching `dprtc.c`.
- Dependencies: forward declaration of `struct fsl_mc_io`; relies on standard kernel integer types.
- Integration role: semantic interface layer above `dprtc-cmd.h`; other code should include this instead of depending on packed MC structs directly.
- Risks: only one IRQ index is exposed; event masks are raw bit constants with no type safety.
- Study notes: treat this as the stable API surface and `dprtc-cmd.h` as the unstable transport detail.
