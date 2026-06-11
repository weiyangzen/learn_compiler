# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.c`
- Purpose: manage the Shared Memory Pool (SMP/MMB blocks) used by scanout clients on capable MDP5 hardware.
- Important symbols: `struct mdp5_smp` caches block sizing and register images; `mdp5_smp_calculate()` derives per-plane block requirements from format/width; `mdp5_smp_assign()` and `mdp5_smp_release()` manipulate per-client bitmaps; `mdp5_smp_prepare_commit()` writes non-double-buffered alloc/FIFO state for new assignments; `mdp5_smp_complete_commit()` finishes release-side cleanup after scanout completes; `mdp5_smp_dump()` exposes current usage.
- Dependencies: format metadata, global state bitmaps, MDP5 register definitions, pipe-to-client mapping from config, DRM printer/debug infrastructure.
- Integration role: bridges atomic resource planning and MMIO programming for a shared buffering pool that cannot be safely updated in a single phase.
- Risks: `pipe2client()` references global `mdp5_cfg->smp.clients[pipe]`, so correctness depends on external config being globally consistent; `write_smp_alloc_regs()` computes `num_regs = blk_cnt / 3 + 1`, which is slightly conservative and assumes register packing; non-double-buffered hardware means ordering bugs would corrupt active scanout.
- Study notes: reserved MMBs are subtracted from dynamic requests rather than represented as reusable allocation; FIFO thresholds are set to quarter/half/three-quarter of assigned entries.
