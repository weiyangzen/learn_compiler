# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.c

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.c`
Purpose: virtual encoder implementation that aggregates one or more physical encoders, manages runtime resource control, DSC/CWB/CDM helpers, IRQ-driven frame completion, mode-set resource binding, vblank/CRC hooks, and commit/kickoff sequencing.

Important symbols/configuration: `struct dpu_encoder_virt` is the core runtime object; `enum dpu_enc_rc_events/states` implements a small resource-control state machine for clocks/IRQs/idle collapse; `dpu_encoder_update_topology` contributes LM/INTF/DSC/CDM needs to CRTC resource selection; `dpu_encoder_prepare_for_kickoff`, `dpu_encoder_kickoff`, and `dpu_encoder_frame_done_callback` form the commit execution path; helper code configures split pipes, dither, DSC, CWB, CDM, and interrupt waits.

Dependencies: uses DRM encoder helpers, DPU RM/global state, physical encoder backends, core IRQ API, DP/DSI/WB helpers from the wider MSM driver, runtime PM, timers/workqueues, and snapshot/tracing support.

Integration role: bridge between CRTC state and hardware-facing physical encoders. It binds reserved pingpongs/CTLs/DSCs/CWBs to physical encoders during mode set, participates in topology negotiation during atomic check, and returns frame/vblank events back to the CRTC.

Risks: resource-control correctness depends on subtle state transitions and concurrent timer/work/IRQ interactions; `frame_busy_mask[0]` is used as a scalar “any busy” test on a bitmap, which works only because the bitmap is stored as words and bit 0’s word is checked directly; several paths assume `cur_master` exists once enabled; clone/CWB paths short-circuit flush/start behavior and are easy to regress; timeout handling can snapshot once and then continue, so repeated latent failures may be partially masked.

Study notes: mentally separate three layers here: virtual encoder policy, physical encoder ops, and data-driven resource binding from the catalog/RM. The file is big, but most functions fit one of those roles.
