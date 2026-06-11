# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-input.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-input.c`
- Purpose: DCMIPP input bridge subdev that adapts either parallel/BT656 or CSI-2-fed input into the internal DCMIPP pipeline, including mbus code normalization and hardware input-port programming.
- Important symbols: `dcmipp_inp_pix_map_list[]` maps sink/source mbus codes to parallel `PRCR` format bits, swap-cycle rules, and CSI datatype IDs. `dcmipp_inp_configure_parallel()` and `dcmipp_inp_configure_csi()` program the relevant hardware path. Format negotiation is handled by `dcmipp_inp_set_fmt()`.
- Dependencies: V4L2 subdev/media APIs, MIPI CSI-2 datatype definitions, DCMIPP common helpers, and bus characteristics stored in `ved.bus` / `ved.bus_type`.
- Integration role: first internal DCMIPP entity after the external sensor/bridge. It validates/propagates pad formats, encodes bus-polarity and sync configuration, and selects the hardware input source before upstream streaming starts.
- Risks: sink/source code pairing is table-driven and somewhat permissive (`dcmipp_inp_pix_map_by_code` matches several combinations), so maintenance errors in the table could silently select the wrong conversion path. JPEG is blocked on BT656. CSI “all data types” mode is used for unknown/JPEG cases.
- Study notes: distinguish `code_sink` from `code_src`: some mappings preserve bytes, others normalize ordering (for example YUYV/UYVY cases). This file is where external bus semantics become DCMIPP register settings.
