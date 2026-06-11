# Research: sources/bpf-next/include/sound/sof.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof.h`
Purpose: top-level SOF host-driver platform description header. Key pieces are firmware/DSP state enums, `sof_loadable_file_profile`, `snd_sof_pdata`, and `sof_dev_desc`, which bind machine tables, IPC flavor, firmware/topology paths, BAR/resource indices, timeouts, and DSP ops; depends on PCI, ASoC, and SOF core structs. Study note: this is the main data model a bus/platform driver fills before instantiating SOF, so mistakes here affect firmware selection, machine probing, and IPC compatibility.
