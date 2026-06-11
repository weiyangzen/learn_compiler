# Research: sources/bpf-next/arch/arm/mm/cache-tauros3.h

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-tauros3.h`
Header defining Tauros3-specific register offsets and bitfields on top of PL310 compatibility, notably `TAUROS3_EVENT_CNT2_*`, `TAUROS3_AUX2_CTRL`, and `TAUROS3_AUX2_CTRL_LINEFILL_BURST8_EN`. Its role is to let [cache-l2x0.c] treat Tauros3 as a PL310-like controller with extra save/restore state. Study note: this file is purely binary-tooling/ABI relevant; the offsets are hardware contract, not policy.
