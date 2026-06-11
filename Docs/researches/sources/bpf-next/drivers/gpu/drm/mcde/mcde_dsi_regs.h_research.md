# Research: sources/bpf-next/drivers/gpu/drm/mcde/mcde_dsi_regs.h

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_dsi_regs.h`
Defines the DSI controller register ABI used by `mcde_dsi.c`: main control, PHY control/status, command-mode/direct-command path, video timing/packet sizing, interrupt status/control, and identification registers. Study this alongside `mcde_dsi_setup_video_mode()` and `mcde_dsi_execute_transfer()` because those functions encode the most nontrivial register semantics.
