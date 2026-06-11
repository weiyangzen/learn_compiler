# Research: sources/bpf-next/sound/soc/intel/avs/mtl.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/mtl.c`
- Purpose: Meteor Lake specific DSP core power/interrupt handling for AVS/ACE 1.x style hardware.
- Important symbols: MTL register offsets/macros for DSP domain power (`MTL_REG_HfDSSCS`, `MTL_REG_DSPCCTL`), interrupt control (`MTL_REG_HfHIPCIE`, `MTL_DWICTL_*`), and IPC message receive path in `avs_mtl_ipc_interrupt()`.
- Dependencies: register helpers from `registers.h`, tracepoints from `trace.h`, generic IPC response handler `avs_dsp_process_response()`, and `adev->spec->hipc` metadata.
- Integration role: supplies platform-specific implementations later reused by DSP ops tables, especially for power sequencing and handling IPC completions/responses.
- Risks/study notes: `avs_mtl_core_reset()` is a stub because ACE 1.x has no logical equivalent; `avs_mtl_core_stall()` treats `UINT_MAX` register reads as harmless and returns success; interrupt flow must clear/re-arm both HIPCCTL and transport registers in a strict order.
