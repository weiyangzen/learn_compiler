# Research: sources/bpf-next/include/media/vsp1.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/vsp1.h`
- Purpose: kernel API for Renesas R-Car VSP1 display/ISP integration, exposing display-unit composition, CRC/writeback, SG mapping, and ISP job submission primitives.
- Important symbols: DU side (`vsp1_du_*`, `struct vsp1_du_lif_config`, `struct vsp1_du_atomic_config`, `struct vsp1_du_atomic_pipe_config`), ISP side (`struct vsp1_isp_buffer_desc`, `struct vsp1_isp_job_desc`, `struct vsp1_vspx_frame_end`, `vsp1_isp_*`).
- Dependencies: uses V4L2 pixel/rectangle structs, DMA addresses, scatterlists, and opaque `struct vsp1_dl_list`.
- Integration role: a subsystem boundary header letting external display/ISP drivers drive the VSP1 hardware through a stable in-kernel service interface instead of direct register programming.
- Risks: comments document hardware-specific constraints, notably ConfigDMA pair count requirements where `<17` pairs are unsafe in different ways; consumers must respect those rules. DMA addresses for multiple planes are explicit and must match the chosen pixel format layout.
- Study notes: the DU half is atomic-style display composition; the ISP half is queued job preparation/run/release. The callback guarantees around `vsp1_du_atomic_flush()` are important for synchronization.
