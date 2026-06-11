# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_comm.h

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_comm.h`
- Purpose: common DP-private types and helper macros for the Hibmc DP implementation.
- Important symbols: `struct hibmc_dp_link`, `struct hibmc_dp_dev`, `HIBMC_DP_LANE_NUM_MAX`, `dp_field_modify`, and `hibmc_dp_reg_write_field`.
- Dependencies/integration: shared by AUX/link/serdes code; wraps MMIO field updates under `dp->lock` and stores DP link caps, training state, DPCD cache, branch info, and AUX handle in one device struct.
- Risks: `hibmc_dp_reg_write_field` is a macro with internal declarations and lock/unlock side effects, so misuse inside complex control flow could be subtle; struct fields imply concurrent access concerns around link training and AUX.
- Study notes: this is the core private state container for Hibmc DP, and the macro-based field writer is the main synchronization primitive visible here.
