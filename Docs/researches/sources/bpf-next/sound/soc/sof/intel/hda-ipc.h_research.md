# Research: sources/bpf-next/sound/soc/sof/intel/hda-ipc.h

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-ipc.h`
- Purpose: defines shared HDA compact-IPC bit layout and PM-gate payload flags, plus Cannonlake IPC function declarations.
- Important symbols: primary-register flags `HDA_IPC_MSG_COMPACT`, `HDA_IPC_RSP`, type helpers `HDA_IPC_TYPE()`, PM message selector `HDA_IPC_PM_GATE`, and payload flags `HDA_PM_NO_DMA_TRACE`, `HDA_PM_PCG`, `HDA_PM_PPG`, `HDA_PM_PG_STREAMING`.
- Dependencies: consumed by IPC send paths in `cnl.c` and power-management code in `hda-dsp.c`.
- Integration role: acts as the narrow contract for compact PM_GATE IPC encoding between driver and firmware.
- Risks/study notes: comments explicitly map the “primary” and “secondary” logical registers across cAVS 1.5 vs sideband IPC hardware, which is important when tracing platform-specific IPC code.
