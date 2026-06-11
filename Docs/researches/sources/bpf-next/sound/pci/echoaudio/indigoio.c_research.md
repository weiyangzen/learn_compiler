# Research: sources/bpf-next/sound/pci/echoaudio/indigoio.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigoio.c`
- Card-definition unit for Indigo IO, a monitor- and vmixer-capable variant with both output and input busses.
- Important symbols/config: `ECHOCARD_HAS_MONITOR`, vmixer support, 2 analog outputs + 2 analog inputs, firmware `indigo_io_dsp.fw`, PCI ID `0x00A0`.
- Dependencies: includes `indigoio_dsp.c`, shared Echo DSP code, and `echoaudio.c`.
- Integration role: configures the generic code for Indigo IO topology.
- Risks: same macro/inclusion coupling; topology constants must stay aligned with DSP expectations.
- Study notes: compare against `indigoio_dsp.c` to see that this variant uses direct `sample_rate` writes rather than `MIA_*` control register selection.
