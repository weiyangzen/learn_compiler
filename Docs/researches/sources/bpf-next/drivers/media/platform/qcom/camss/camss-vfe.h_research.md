# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe.h

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe.h`
Purpose: Core VFE data model and public API for CAMSS VFE modules.

Important symbols/configuration:
- Pad IDs and counts: `MSM_VFE_PAD_SINK`, `MSM_VFE_PAD_SRC`, `MSM_VFE_PADS_NUM`.
- Timeouts/constants: `VFE_HALT_TIMEOUT_MS`, `VFE_FRAME_DROP_VAL`, `MSM_VFE_IMAGE_MASTERS_NUM`.
- `enum vfe_output_state` and `enum vfe_line_id` define the main state and topology vocabulary.
- `struct vfe_output` stores WM allocation, active buffers, pending list, generation-specific runtime fields (`gen1.active_buf/wait_sof`, `gen2.active_num`), completions, and sequence counters.
- `struct vfe_line` ties one V4L2 subdev line to pads, formats, crop/compose, a `camss_video`, and a `vfe_output`.
- `struct vfe_hw_ops` is the generic backend ABI; `struct vfe_isr_ops` is the logical ISR callback set.
- `struct vfe_subdev_resources` describes SoC resource properties including lite/VBIF/power-domain flags and format tables.
- `struct vfe_device` is the runtime object tying clocks, MMIO, lines, completions, locks, mappings, ops, and power state together.

Dependencies:
- Includes `camss-video.h` and `camss-vfe-gen1.h`, so it is the crossroad between video-node plumbing and Gen1 specifics.

Integration role:
- Shared contract used by `camss.c`, `camss-vfe.c`, Gen1/Gen3 implementations, and per-SoC register backends.

Risks:
- `vfe_output` uses a generation-tagged union without explicit runtime tagging beyond backend selection; misuse across generations would corrupt semantics.
- `wm_idx[3]` assumes at most three WMs per output.

Study notes:
- This header is the best entry point for understanding the driver’s layering and state ownership before reading implementation files.
