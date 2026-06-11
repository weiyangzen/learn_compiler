# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-vin.h

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-vin.h`
- Purpose: shared internal contract for the VIN driver split across core/DMA/V4L2 files.
- Important symbols: `struct rvin_dev` carries device, V4L2, queue, buffer, routing, format, crop/compose, and scaler state; `struct rvin_group` models the system-wide media group and remote-subdevice slots; `struct rvin_info` and `struct rvin_group_route` encode SoC capability/topology.
- Configuration/constants: `HW_BUFFER_NUM` is 3, `HW_BUFFER_MASK` is `0x7f` for address alignment, `RCAR_VIN_NUM` is 32. `RVIN_REMOTES_MAX` is derived from CSI and ISP enum maxima.
- Dependencies/integration: exposes prototypes for DMA/V4L2 helpers and scaler/routing utilities used across objects.
- Integration role: centralizes capability flags like `use_isp`, `nv12`, `raw10`, and the scaler callback hook that drive runtime behavior elsewhere.
- Risks: comments document several hardware assumptions, especially route semantics and alignment constraints; these are contractually important because multiple C files depend on them without revalidating.
- Study notes: read this first when navigating the VIN code; it explains the division between group topology, parallel input support, and per-device streaming state.
