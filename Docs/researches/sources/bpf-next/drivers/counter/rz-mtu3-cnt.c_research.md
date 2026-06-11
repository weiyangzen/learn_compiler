# Research: sources/bpf-next/drivers/counter/rz-mtu3-cnt.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/rz-mtu3-cnt.c`
Purpose: Renesas RZ/G2L MTU3a Counter driver supporting separate 16-bit counters and a cascaded 32-bit mode. Key symbols are channel-selection helpers, lock/validity guards, count/function/direction/ceiling/enable callbacks, device-level extensions for cascade mode and external phase clock select, and channel init/terminate helpers. Dependencies include the MTU3 MFD/shared register API, runtime PM, clock control, and the Counter core. Integration role: exposes three logical counts over two hardware channels plus device-level configuration knobs. Risks/study notes: logical validity depends on shared `TMDR3.LWA`, so some counters become invalid or busy depending on cascade state; enable paths allocate/release shared channels dynamically, making ownership and PM balancing the main things to trace.
