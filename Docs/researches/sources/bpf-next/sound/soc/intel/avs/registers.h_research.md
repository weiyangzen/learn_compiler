# Research: sources/bpf-next/sound/soc/intel/avs/registers.h

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/registers.h`
- Purpose: central register map and MMIO helper macros for AVS/HD-Audio DSP interaction across multiple platform generations.
- Important symbols: PCI power/clock gating bits; generic ADSPCS/IPC registers; SKL/CNL/MTL IPC register blocks; SRAM window layout macros; `snd_hdac_adsp_read*/write*/update*` and polling wrappers.
- Dependencies: kernel I/O helpers, iopoll, size macros, and `adev->spec` layout fields for SRAM window calculations.
- Integration role: low-level hardware abstraction used everywhere power, IPC, logs, and SRAM mailbox accesses occur.
- Risks/study notes: many macros are generation-specific and coexist in one header, so using the wrong block for a platform would be subtle; helpers assume `adev->dsp_ba` is mapped and valid; SRAM window math underpins firmware log/status/mailbox accesses.
