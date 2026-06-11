# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_vid.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_vid.c`
Implements video-mode encoder setup and teardown: DRM mode translation into interface timing, programmable fetch, flush programming, vblank completion, and timing-engine enable/disable sequencing. Key dependencies are format lookup/DSC helpers, CTL flush APIs, INTF timing APIs, and snapshot-on-failure paths; main risks are timing math correctness, split/420 horizontal halving, dual-CTL single-flush exceptions, and disable paths that rely on extra vsync waits to guarantee latch completion.
